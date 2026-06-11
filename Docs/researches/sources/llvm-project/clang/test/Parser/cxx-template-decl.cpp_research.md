# Research: sources/llvm-project/clang/test/Parser/cxx-template-decl.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx-template-decl.cpp`
- Purpose: very broad template-declaration parser suite: malformed headers, template-template params, shadowing, explicit specialization/instantiation errors, and recovery/crash regressions.
- Key items: early `export`/`template < ;` failures, many `shadow*` cases, `PR17637`, `explicit_partial_specializations`, `broken_baseclause`, `PR45239`, `PR46231`, `PR99933`.
- Role / risks / notes: core coverage for template grammar across GNU++14/17 and delayed parsing. High-value study targets are shadowing diagnostics, template-template parameter parsing, and malformed base clauses.
