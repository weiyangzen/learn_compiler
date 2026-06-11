# Research: sources/llvm-project/clang/include/clang/CIR/Dialect/IR/CIRDialect.td

Source group: `group-004798-4aaf0892e3c6`
Grouped report: `Docs/researches/groups/group-004798-4aaf0892e3c6_research.md`

## `sources/llvm-project/clang/include/clang/CIR/Dialect/IR/CIRDialect.td`
- Purpose: TableGen declaration of the CIR dialect itself.
- Important symbols/config: dialect name `cir`, summary/namespace, `useDefaultAttributePrinterParser = 1`, `hasConstantMaterializer = 1`, and a long `extraClassDeclaration` listing canonical attribute-name strings (`cir.lang`, `cir.opt_info`, `cir.record_layouts`, CUDA/AMDGPU names, call/result/arg attrs, etc.) plus `registerAttributes`, `registerTypes`, `parseType`, `printType`.
- Dependencies: MLIR `OpBase.td`.
- Integration role: defines dialect identity and the generated dialect class contract, including constant materialization support used by canonicalization/folding.
- Risks: attribute-name strings are effectively part of the ABI between handwritten code, generated ops, and textual IR; renaming any of them is broad-impact.
- Study notes: the `extraClassDeclaration` is the practical reference for well-known CIR module/function attribute keys.
