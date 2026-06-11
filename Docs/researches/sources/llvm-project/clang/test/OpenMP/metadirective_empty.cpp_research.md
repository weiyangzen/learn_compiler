# Research: sources/llvm-project/clang/test/OpenMP/metadirective_empty.cpp

Source group: `group-005882-187eb2fa08b6`
Grouped report: `Docs/researches/groups/group-005882-187eb2fa08b6_research.md`

## `sources/llvm-project/clang/test/OpenMP/metadirective_empty.cpp`
- Purpose: codegen test for metadirective branches whose selected directive is empty (`:`) or explicit `nothing`.
- Important symbols/config: both pragmas use `when(implementation={vendor(llvm)} : ...)` so the selected branch is non-parallel; `FileCheck` expects plain serial `for` loops, not OpenMP runtime calls.
- Dependencies/integration/risk: validates “valid but empty” directive semantics. Important edge case because parser success must not imply runtime lowering.
