# Research: sources/llvm-project/clang/test/OpenMP/requires_messages.cpp

Source group: `group-005909-fd2c2f8280d0`
Grouped report: `Docs/researches/groups/group-005909-fd2c2f8280d0_research.md`

## `sources/llvm-project/clang/test/OpenMP/requires_messages.cpp`
- Purpose: broad negative test for `#pragma omp requires` parsing, placement, version-gated clauses, and translation-unit uniqueness rules.
- Important configuration: default OpenMP, OpenMP 99 (`OMP99`), and OpenMP 60 (`OMP60`) runs with separate verifier prefixes.
- Important symbols: global `int a;`, namespace-scope repeated directives, template `foo`, class `C`, and `main` to test invalid non-file-scope placement.
- Dependencies: parser, directive placement rules, TU-global clause tracking, OpenMP version gating, and warning paths for ignored trailing tokens.
- Integration role: this is the main semantic stress test for `requires`. It covers unexpected clauses (`allocate`, `nowait`), duplicate clauses on one directive and across the TU, malformed `atomic_default_mem_order(...)` syntax, invalid modifiers, scope restrictions, and version-specific `reverse_offload` / `self_maps`.
- Risks covered: permissive parsing that accepts bad clauses, missing cross-TU duplicate tracking, incorrect scope acceptance inside templates/classes/functions, and version-gating mistakes.
- Study notes: the repeated note annotations are intentional evidence that uniqueness is tracked globally, not per namespace or per declaration context.
