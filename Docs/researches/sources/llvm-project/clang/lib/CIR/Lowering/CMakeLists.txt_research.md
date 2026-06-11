# Research: sources/llvm-project/clang/lib/CIR/Lowering/CMakeLists.txt

Source group: `group-004869-351d0234c790`
Grouped report: `Docs/researches/groups/group-004869-351d0234c790_research.md`

## `sources/llvm-project/clang/lib/CIR/Lowering/CMakeLists.txt`
- Purpose: builds the common CIR lowering library `clangCIRLoweringCommon` and adds the `DirectToLLVM` subdirectory.
- Important symbols/configuration: sources are `CIRPasses.cpp` and `LoweringHelpers.cpp`; links CIR core, CIR transforms, MLIR transforms/support, and dialect libs.
- Dependencies/integration: this is the shared lowering layer used before the direct-to-LLVM backend.
- Risks/study notes: the split between common lowering and `DirectToLLVM` is explicit here.
