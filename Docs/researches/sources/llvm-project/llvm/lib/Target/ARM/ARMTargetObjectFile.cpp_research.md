# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMTargetObjectFile.cpp

Source group: `group-006485-bda692487d70`
Grouped report: `Docs/researches/groups/group-006485-bda692487d70_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMTargetObjectFile.cpp`
- Implements ARM ELF object-file lowering customizations: relocation-expression formation, static-base register choice, execute-only section handling, EH type references, and TLS debug symbol references.
- Important behaviors are `PLTRelativeSpecifier = ARM::S_PREL31`, `getStaticBase() -> R9`, AEABI-specific `LSDASection = nullptr`, creation of an execute-only `.text` section with `SHF_ARM_PURECODE`, and ARM-specific `MCExpr` construction for GOTPCREL, RWPI, target2, and TLSLDO references.
- This integrates into code emission through `createTLOF` in the target machine; risks are ABI-specific branching in section/relocation policy and per-function execute-only decisions that can split code into differently flagged sections.
