# Research: sources/llvm-project/clang/test/OpenMP/threadprivate_ast_print.cpp

Source group: `group-006016-eea58376ccb3`
Grouped report: `Docs/researches/groups/group-006016-eea58376ccb3_research.md`

## `sources/llvm-project/clang/test/OpenMP/threadprivate_ast_print.cpp`
- Purpose: AST-print regression for `#pragma omp threadprivate`, including globals, namespace members, class statics, template statics, local statics, duplicates, and PCH round-trips.
- Important symbols/config: `St1::b`, globals `a`/`b`/`d`, template `ST<T>::m`, templated `foo<T>()` with local static `v`, namespace `ns::a`, and `CHECK` lines over pretty-printed source rather than IR.
- Dependencies/integration: covers AST serialization/deserialization (`emit-pch`/`include-pch`), target triples with and without TLS-style OpenMP implementation, and correct pretty-print spelling of threadprivate declarations.
- Risks/study notes: printer stability is the main concern; template specialization printing (`foo<int>()`) and qualified names (`St1::b`, `ns::a`) are the high-signal cases, along with ensuring duplicate pragmas remain duplicated in output.
