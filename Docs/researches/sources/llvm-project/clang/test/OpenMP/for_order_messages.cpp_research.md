# Research: sources/llvm-project/clang/test/OpenMP/for_order_messages.cpp

Source group: `group-005870-ee74b541fdae`
Grouped report: `Docs/researches/groups/group-005870-ee74b541fdae_research.md`

## `sources/llvm-project/clang/test/OpenMP/for_order_messages.cpp`
- Purpose: semantic test for restrictions inside `order(concurrent)` regions across OpenMP 5.0, 5.1/5.2, and 6.0.
- Important symbols/configuration: `omp_get_num_threads()` as the banned runtime call, nested `atomic`, `unroll`, `target`, and several combined constructs under `order(concurrent)` or `order(reproducible|unconstrained: concurrent)`.
- Dependencies: OpenMP version gating, construct-nesting checks, and runtime-API call detection within concurrent-order regions.
- Integration role: encodes the rule evolution stated in the header comment: OMP 5.x allows only a restricted set of strictly nestable constructs, while OMP 6.0 additionally permits `atomic` and loop-transformation constructs.
- Risks: easy to destabilize when the frontend’s allowed-construct tables or diagnostic wording change; version splits must stay aligned with spec interpretation.
- Study notes: concise but high-value for spec evolution. The file is mostly about region legality rather than loop form, so it complements `for_loop_messages.cpp`.
