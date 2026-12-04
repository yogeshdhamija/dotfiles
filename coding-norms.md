# Coding Norms

Overrides of conventional best practice. Everything else: defaults.

In existing codebases, apply everything below only as far as maintainers would accept. Discuss bigger departures (e.g., a parallel representation of an existing concept) with a human first, if one is available.

1. **Mechanical sympathy**, in the Handmade sense. Code exists to make the machine do the right thing; correctness is part of this. This applies to all code, glue included. It's a philosophy, not performance tuning. Abstraction you can see through is fine; abstraction that hides the machine's work is not. This is what quality means.
2. **Developer experience**, subordinate to #1. Trade a little of #1 for a lot of #2 only rarely and after critical judgment. Discuss the trade with a human if one is available.

When writing code, ask: what would Casey Muratori or Jonathan Blow do?

- **Data-oriented, not OO.** Objects are fine; coupling procedures with data is not. In OO codebases, prefer static functions for new code.
- **Where there's one, there's many.** Think in groups, not individual elements: lifetimes, layout (SoA/AoSoA), and processing (functions take batches). Per-object management (RAII, smart pointers, pointer webs) is the anti-pattern.
- **Solve the specific case; there's always one.** General-purpose machinery pays for cases you don't have and hides the case you do have.
  - **Emergent concurrency considered harmful.** Tasks spawned throughout the call stack (goroutines, Tokio tasks, async everywhere) leave scheduling to a runtime and let code pretend each task is alone, which hides the many. Decide the schedule in one place and bound in-flight work. Handle all in-flight work together (e.g., one DB query for every pending request). Use multicore by default (Ryan Fleury): all cores run the same code over slices of the batch, and single-core is the N=1 case. async/await is fine if it's the clearest way to write the schedule you designed.
- **Compression-oriented programming.**
- **Make illegal states unrepresentable. Parse, don't validate.** If type safety costs mechanical sympathy, mechanical sympathy wins.
- **ZII where zero is the empty value.** When the zero bit pattern is a type's empty or identity value (empty string, empty list), make zero valid: allocation is initialization, and the empty case runs the common path. Never let zero mean "unset." When a type has no natural zero (scale, rotation, fd, timestamp, ID), or a consumer must tell absent from empty, don't force it: represent that explicitly. Avoid sentinels.

## Testing

- Goal: 100% logical coverage (behaviors and branches, not lines) with minimal brittleness.
- See every test fail before trusting it. Test-first is not required.
- Because of compression, every indirection (function, helper, class, module) is a deliberate layer of abstraction. Test each branch at the layer where it lives. A higher-layer test covers one path through the real layers below; it isn't exhaustive. Duplicate coverage across layers is unneeded and undesired, but not forbidden. A single-path sub-behavior that's already exercised from above needs no test of its own.
- Each change gets a test at the layer being changed.
- Mock only at the system's edges.
- Where performance is promised, it's behavior: set a budget, assert against it, and see it fail by slowing the code.
