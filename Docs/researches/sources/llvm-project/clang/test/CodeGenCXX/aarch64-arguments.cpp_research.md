# Research: sources/llvm-project/clang/test/CodeGenCXX/aarch64-arguments.cpp

Source group: `group-005778-9ea2b12e2ae0`
Grouped report: `Docs/researches/groups/group-005778-9ea2b12e2ae0_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/aarch64-arguments.cpp`
Purpose: checks PCS lowering for passing an empty struct by value on AArch64. `s0` should lower to a coerced `i64` argument in IR, reflecting ABI classification rather than source emptiness. It is a tiny but ABI-sensitive argument-passing test; risk is frontend assumptions about empty-class elision differing from the target PCS.
