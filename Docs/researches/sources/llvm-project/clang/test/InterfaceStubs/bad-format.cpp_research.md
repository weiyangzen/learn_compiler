# Research: sources/llvm-project/clang/test/InterfaceStubs/bad-format.cpp

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/InterfaceStubs/bad-format.cpp`
Purpose: negative driver test for invalid and deprecated interface-stub format names. Important config: repeated `not %clang -emit-interface-stubs -interface-stub-version=...` invocations and diagnostic `FileCheck` prefixes for each deprecated alias. Integration: validates command-line option validation and user-facing error text. Risks/study: brittle to diagnostic wording changes; test value is in precise UX.
