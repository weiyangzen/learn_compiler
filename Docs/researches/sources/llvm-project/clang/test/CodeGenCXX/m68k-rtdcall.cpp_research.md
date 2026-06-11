# Research: sources/llvm-project/clang/test/CodeGenCXX/m68k-rtdcall.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/m68k-rtdcall.cpp`
- Purpose: checks `m68k_rtd` calling convention propagation to member functions and lambdas.
- Important symbols/config: `A::member()` and local lambda in `test()` both annotated `__attribute__((m68k_rtd))`.
- Dependencies/integration: m68k Linux target; verifies emitted functions use `m68k_rtdcc`.
- Risks/study notes: target-specific calling-convention surface test.
