# Research: sources/llvm-project/clang/include/clang/CIR/Passes.h

Source group: `group-004799-2b9fe78073d2`
Grouped report: `Docs/researches/groups/group-004799-2b9fe78073d2_research.md`

## `sources/llvm-project/clang/include/clang/CIR/Passes.h`
Purpose: declares CIR-to-LLVMIR-dialect lowering pass entry points at the broader `clang/CIR` layer. Important symbols: `cir::direct::createConvertCIRToLLVMPass` and `populateCIRToLLVMPasses`. Dependencies: MLIR pass API. Integration role: separates whole-pipeline lowering from dialect-local pass declarations in `clang/CIR/Dialect/Passes.h`. Risks/study notes: naming distinguishes “to LLVMIR dialect” from direct LLVM IR emission; pipeline composition details are not visible here.
