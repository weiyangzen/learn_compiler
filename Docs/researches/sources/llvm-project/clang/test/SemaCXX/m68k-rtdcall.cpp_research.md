# Research: sources/llvm-project/clang/test/SemaCXX/m68k-rtdcall.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/m68k-rtdcall.cpp`
- `Purpose / integration`: Target-specific attribute acceptance test for `m68k_rtd` on member functions and lambdas.
- `Key points`: Compiled only for `m68k-linux-gnu`; `A::member` and a lambda with parameter `int b` both carry `__attribute__((m68k_rtd))`. Integration role is frontend attribute parsing and applicability on closure call operators.
