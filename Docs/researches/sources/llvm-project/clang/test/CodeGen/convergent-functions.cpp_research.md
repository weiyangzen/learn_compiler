# Research: sources/llvm-project/clang/test/CodeGen/convergent-functions.cpp

Source group: `group-005764-f0965a3ba2b9`
Grouped report: `Docs/researches/groups/group-005764-f0965a3ba2b9_research.md`

## `sources/llvm-project/clang/test/CodeGen/convergent-functions.cpp`
- Purpose: checks the `-fconvergent-functions` flag adds LLVM `convergent` to function attributes.
- Important symbols/configuration: single `func(void)`; dual run lines with and without the flag on `i386-pc-win32`.
- Dependencies/integration/risk/study notes: minimal attribute-plumbing test; useful if studying how frontend flags map to IR function attributes.
