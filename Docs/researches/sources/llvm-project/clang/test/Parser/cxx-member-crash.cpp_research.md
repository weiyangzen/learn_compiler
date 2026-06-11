# Research: sources/llvm-project/clang/test/Parser/cxx-member-crash.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx-member-crash.cpp`
- Purpose: crash-only test for badly formed out-of-class member definition inside a template-heavy iostream-like snippet.
- Key items: incomplete standard-like declarations, nested `_M_extract_float` definition.
- Role / risks / notes: diagnostics are intentionally unimportant; only “8 errors generated” matters. Useful for parser robustness under dense dependent syntax.
