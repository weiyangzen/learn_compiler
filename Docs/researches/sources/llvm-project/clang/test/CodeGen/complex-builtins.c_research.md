# Research: sources/llvm-project/clang/test/CodeGen/complex-builtins.c

Source group: `group-005763-cf200b8f8668`
Grouped report: `Docs/researches/groups/group-005763-cf200b8f8668_research.md`

## `sources/llvm-project/clang/test/CodeGen/complex-builtins.c`
- Purpose: large declaration/attribute test for many complex math builtins, especially their emitted library signatures and memory-effect attributes under `-fmath-errno` vs default.
- Important symbols/configuration: covers `cabs`, `cacos`, `ccos`, `cexp`, `cproj`, `cpow`, `csqrt`, etc.; explicitly checks that `creal`, `cimag`, and `conj` do not lower to libcalls.
- Dependencies/integration: validates emitted function prototypes and attributes like `memory(none)`, `nounwind`, and `willreturn` for different precisions and ABI passing conventions.
- Risks/study notes: this file documents which complex builtins remain pure intrinsics/IR transformations and which map to external libcalls with errno-sensitive attributes.
