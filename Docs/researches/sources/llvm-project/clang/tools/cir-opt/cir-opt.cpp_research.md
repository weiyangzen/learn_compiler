# Research: sources/llvm-project/clang/tools/cir-opt/cir-opt.cpp

Source group: `group-006097-8a6e216702aa`
Grouped report: `Docs/researches/groups/group-006097-8a6e216702aa_research.md`

## `sources/llvm-project/clang/tools/cir-opt/cir-opt.cpp`
- Purpose: CIR analogue of `mlir-opt`, with custom dialect and pass registration.
- Important symbols/configuration: registers dialects (`Builtin`, `CIR`, `MemRef`, `LLVM`, `DLTI`, `OpenMP`), OpenMP extensions, individual CIR passes (`createCIRCanonicalizePass`, `createCIRSimplifyPass`, `createCIRFlattenCFGPass`, `createCIREHABILoweringPass`, `createHoistAllocasPass`, `createGotoSolverPass`, `createCXXABILoweringPass`, `createCallConvLoweringPass`), and pipeline `"cir-to-llvm"` via `cir::direct::populateCIRToLLVMPasses`.
- Dependencies/integration: uses MLIR pass registry/main entrypoint and CIR lowering libraries; built as a standalone tool via CMake above.
- ABI/binary-tooling relevance: the registered passes include EH ABI, C++ ABI, calling convention lowering, and CIR-to-LLVM lowering, so this tool sits directly on ABI-shaping paths.
- Risks/study notes: comment admits this is largely copied from `MlirOptMain.cpp`; pass registration is manual, so drift from upstream MLIR conventions is an ongoing maintenance risk.
