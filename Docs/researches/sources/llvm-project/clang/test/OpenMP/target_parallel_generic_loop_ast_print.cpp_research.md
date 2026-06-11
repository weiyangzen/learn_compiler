# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_generic_loop_ast_print.cpp

Source group: `group-005936-897e184d3fe7`
Grouped report: `Docs/researches/groups/group-005936-897e184d3fe7_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_generic_loop_ast_print.cpp`
- Purpose: AST-print and PCH round-trip coverage for the generic OpenMP `target parallel loop` construct.
- Important symbols/config: template `templ_foo<T,C,D>`, explicit specialization printing check for `templ_foo<int,2,0>`, and `test()` cases covering `map`, `collapse`, `private`, `lastprivate`, `order(concurrent)`, `reduction`, `bind`, `num_threads`, `default(none)`, `uses_allocators`, `allocate`, `if`, `device`, `proc_bind`, `shared`, and `depend`.
- Dependencies: parser, AST serialization/deserialization, pragma pretty-printer canonicalization, and Clang’s normalized clause rendering (`map(MTX)` prints as `map(tofrom: MTX)`).
- Integration role: ensures accepted source is re-emitted in stable canonical form across direct parse and PCH reload, which is important for AST printer tests and for detecting regressions in clause preservation/order.
- Risks/study notes: printer tests are intentionally formatting-sensitive; clause ordering, spacing normalization, or default map-kind printing changes will fail FileCheck even if semantics are unchanged.
