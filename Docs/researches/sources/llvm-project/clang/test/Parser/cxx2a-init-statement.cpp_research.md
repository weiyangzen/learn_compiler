# Research: sources/llvm-project/clang/test/Parser/cxx2a-init-statement.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx2a-init-statement.cpp`
- Purpose: C++20 init-statement tests mixed with conditions and range-for declarations.
- Key items: template `A`, function pointer alias `F`, `Convertible`, several `for (init; cond/range)` variants.
- Role / risks / notes: parser must decide early whether the second clause is a condition or for-range-declaration and apply context-specific diagnostics.
