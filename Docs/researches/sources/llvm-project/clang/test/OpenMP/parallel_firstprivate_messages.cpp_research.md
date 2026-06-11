# Research: sources/llvm-project/clang/test/OpenMP/parallel_firstprivate_messages.cpp

Source group: `group-005894-1ab10b6c8690`
Grouped report: `Docs/researches/groups/group-005894-1ab10b6c8690_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_firstprivate_messages.cpp`
Purpose: Sema diagnostics test for `firstprivate` clause parsing and legality in C++.

Important symbols/configuration:
- Covers both `-fopenmp` and `-fopenmp-simd`.
- Fixtures are chosen to probe copy-constructibility and object completeness:
  - incomplete `S1`
  - copyable const objects/arrays (`b`, `ba`, `c`, `ca`, `da`)
  - inaccessible copy ctors (`S4`, `S5`)
  - `threadprivate` globals `h` and `A::x`
- Includes one warning-only case: uninitialized local `fp` used as `firstprivate`.

Dependencies/integration role:
- Confirms parser behavior for malformed `firstprivate` and `allocate` clauses.
- Confirms semantic rules:
  - entities must be variables
  - incomplete types are rejected
  - const objects can be copied but remain const in-region
  - `threadprivate`/TLS variables cannot be `firstprivate`
  - a variable cannot be both `private` and `firstprivate`

Risks:
- Parser-error bundles in the long mixed `firstprivate ... allocate ...` line are intentionally dense and fragile.
- Warning text for uninitialized use may shift with broader diagnostic changes.

Study notes:
- This file complements the codegen suite by front-loading legality checks.
- The distinction between allowed const copies and forbidden assignment to the copied const object is explicit in the `d` example.
- `firstprivate(j)` where `j` is a reference is accepted; that is a useful edge case to remember.
