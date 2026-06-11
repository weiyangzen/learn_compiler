# Research: sources/llvm-project/clang/test/CodeGenCXX/aix-alignment.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/aix-alignment.cpp`
- Purpose: AIX ABI regression covering array-new cookie layout, delete[] cookie lookup, and `sret`/copy alignment for aggregate returns on 32-bit vs 64-bit AIX.
- Key points: `B *allocBp()` checks `new B[0]` allocation size type-width; `bar()` checks cookie load via target-specific pointer arithmetic; `D foo(D x)` checks `sret(%struct.D) align 4` and `llvm.memcpy` width differences (`i32` vs `i64`). Risks/study notes: the file is mostly ABI layout validation, not semantic behavior.
