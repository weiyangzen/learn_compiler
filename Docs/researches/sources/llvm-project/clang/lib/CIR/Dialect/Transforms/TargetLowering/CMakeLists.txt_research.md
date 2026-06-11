# Research: sources/llvm-project/clang/lib/CIR/Dialect/Transforms/TargetLowering/CMakeLists.txt

Source group: `group-004869-351d0234c790`
Grouped report: `Docs/researches/groups/group-004869-351d0234c790_research.md`

## `sources/llvm-project/clang/lib/CIR/Dialect/Transforms/TargetLowering/CMakeLists.txt`
- Purpose: builds the `MLIRCIRTargetLowering` library.
- Important symbols/configuration: sources include ABI rewrite, C++ ABI, module/target info, Itanium lowering, and target-specific address-space mappings; links `clangBasic`, `MLIRABI`, `MLIRCIR`, `MLIRCIRInterfaces`, `MLIRLLVMDialect`, and `TargetParser`.
- Dependencies/integration: this is the transform/lowering support library consumed by higher CIR lowering stages, including direct-to-LLVM lowering.
- Risks/study notes: build file shows the component split clearly: generic lowering core plus per-target mapping files.
