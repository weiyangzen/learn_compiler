# Research: sources/llvm-project/llvm/lib/Target/Lanai/LanaiRegisterInfo.td

Source group: `group-006519-6f8d1569f2cc`
Grouped report: `Docs/researches/groups/group-006519-6f8d1569f2cc_research.md`

## `sources/llvm-project/llvm/lib/Target/Lanai/LanaiRegisterInfo.td`
Purpose: TableGen register-file definition. Important symbols: `LanaiReg`, aliases for `PC/SP/FP/RV/RR1/RR2/RCA`, special status register `SR`, allocatable `GPR` class, and non-allocatable `CCR` class. Dependencies/integration: generates register enums/descriptors used throughout codegen, MC, asm printer, and predicate handling. Risks/study notes: `GPR` includes architectural constants/aliases like `R0` and `R1` late in the class; many are later reserved in C++, so register-class membership and reserving rules must be read together.
