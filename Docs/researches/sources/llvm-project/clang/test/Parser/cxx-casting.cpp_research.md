# Research: sources/llvm-project/clang/test/Parser/cxx-casting.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx-casting.cpp`
- Purpose: exercises all C++ named casts, `<::` digraph hazards, template-id parsing, and several crash/regression cases.
- Key items: `const_cast_test`, `dynamic_cast_test`, `reinterpret_cast_test`, `static_cast_test`; namespaces `test1`, `test2`, `test3`; PR19748/19751/13619.
- Role / risks / notes: integration hotspot between lexer digraph handling and parser cast/template parsing across C++98/11/14. Study the many `expected-error` lines around `<::`, macros `LC/LCC`, and C-style cast ambiguities.
