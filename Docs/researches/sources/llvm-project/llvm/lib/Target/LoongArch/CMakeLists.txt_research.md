# Research: sources/llvm-project/llvm/lib/Target/LoongArch/CMakeLists.txt

Source group: `group-006520-d6115f0e5cf1`
Grouped report: `Docs/researches/groups/group-006520-d6115f0e5cf1_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/CMakeLists.txt`
Top-level build definition for the LoongArch LLVM backend. It sets `LLVM_TARGET_DEFINITIONS` to `LoongArch.td`, generates the major backend artifacts (`GenAsmMatcher`, `GenInstrInfo`, `GenDisassemblerTables`, `GenRegisterInfo`, `GenSubtargetInfo`, etc.), defines the `LoongArchCodeGen` target with its core backend source list and link dependencies, and then pulls in `AsmParser`, `Disassembler`, `MCTargetDesc`, and `TargetInfo` subdirectories. Study note: this file is the quickest index of backend component boundaries and generated-file dependencies.
