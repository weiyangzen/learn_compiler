# Research: sources/llvm-project/clang/lib/CIR/Lowering/DirectToLLVM/CMakeLists.txt

Source group: `group-004869-351d0234c790`
Grouped report: `Docs/researches/groups/group-004869-351d0234c790_research.md`

## `sources/llvm-project/clang/lib/CIR/Lowering/DirectToLLVM/CMakeLists.txt`
- Purpose: builds `clangCIRLoweringDirectToLLVM`, the final CIR-to-LLVM lowering library.
- Important symbols/configuration: sources are `LowerToLLVM.cpp` and `LowerToLLVMIR.cpp`; links common lowering, `MLIRCIRTargetLowering`, CIR transforms, and LLVM/OpenMP translation libs; adds a private include path to `TargetLowering`.
- Dependencies/integration: consumed by `CIRGenAction`’s direct lowering path and depends on the target-lowering support built earlier.
- Risks/study notes: the private include path is a clue that direct LLVM lowering reaches into target-lowering internals rather than a narrower public API.
