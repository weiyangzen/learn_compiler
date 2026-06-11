# Research: sources/llvm-project/llvm/include/llvm/IR/IntrinsicsRISCVXAndes.td

Source group: `group-006212-abe69b139d5b`
Grouped report: `Docs/researches/groups/group-006212-abe69b139d5b_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/IntrinsicsRISCVXAndes.td`
- Purpose: Andes vendor-extension addendum under the `llvm.riscv.*` prefix.
- Important symbols/configuration: scalar Andes performance ops (`int_riscv_nds_ffb`, `ffzmism`, `ffmism`, `flmism`) use generic integer polymorphism with `IntrNoMem` and `IntrSpeculatable`; vector Andes ops reuse parent-file RVV classes such as `RISCVConversionUnMasked`, `RISCVUSLoad`, `RISCVBinaryAAXRoundingMode`, and `RISCVTernaryWide`.
- Dependencies: explicitly depends on class definitions from `IntrinsicsRISCV.td`; no local helper classes are introduced.
- Integration role: extends the shared RISC-V intrinsic namespace with Andes-specific scalar and vector instructions while preserving the same masked/unmasked/vector typing conventions as base RVV intrinsics.
- Risks: because these defs piggyback on generic RVV classes, any mismatch between Andes instruction semantics and the reused class contract would be subtle. The file is compact, so semantic mistakes would likely be in class selection rather than signature spelling.
- Study notes: this file is mainly a mapping layer from Andes feature names to preexisting RVV intrinsic templates; it is best read alongside the corresponding template classes in `IntrinsicsRISCV.td`.
