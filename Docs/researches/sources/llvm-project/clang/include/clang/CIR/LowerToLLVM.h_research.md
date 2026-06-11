# Research: sources/llvm-project/clang/include/clang/CIR/LowerToLLVM.h

Source group: `group-004799-2b9fe78073d2`
Grouped report: `Docs/researches/groups/group-004799-2b9fe78073d2_research.md`

## `sources/llvm-project/clang/include/clang/CIR/LowerToLLVM.h`
Purpose: declares the high-level API for lowering a CIR MLIR module directly to LLVM IR. Important symbol: `cir::direct::lowerDirectlyFromCIRToLLVMIR`, with optional temp-save filename and VFS handle. Dependencies: LLVM context/module/VFS and MLIR `ModuleOp`. Integration role: top-level bridge from CIR pipeline into concrete LLVM IR module generation. Risks/study notes: return is owning `std::unique_ptr<llvm::Module>` and may be null on failure; optional VFS implies temp emission can be redirected/virtualized.
