# Research: sources/llvm-project/llvm/include/llvm/IR/IntrinsicsRISCVXTHead.td

Source group: `group-006212-abe69b139d5b`
Grouped report: `Docs/researches/groups/group-006212-abe69b139d5b_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/IntrinsicsRISCVXTHead.td`
- Purpose: T-Head vendor vector intrinsic definitions.
- Important symbols/configuration: introduces one custom masked class `RISCV_TH_VdotTernaryWideMasked` and one multiclass `RISCV_TH_VdotTernaryWide`, then instantiates four dot-product-like ops (`th_vmaqa`, `th_vmaqau`, `th_vmaqasu`, `th_vmaqaus`).
- Dependencies: depends directly on `RISCVVIntrinsic` and `RISCVTernaryWideUnMasked` from `IntrinsicsRISCV.td`; masked form adjusts the mask type relation with `LLVMScalarOrSameVectorWidth<2, llvm_i1_ty>`.
- Integration role: plugs T-Head packed-dot-product instructions into the same RVV-style intrinsic ecosystem, including masked and unmasked variants.
- Risks: the custom masked class differs from the generic `RISCVTernaryWideMasked`, so mask/source type relationships deserve attention during lowering and future refactors.
- Study notes: this is a minimal specialization file; the interesting part is not the four defs themselves but why T-Head needed a custom masked wide-ternary signature.
