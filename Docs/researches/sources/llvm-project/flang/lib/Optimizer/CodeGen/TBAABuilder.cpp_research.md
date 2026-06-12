# Research: sources/llvm-project/flang/lib/Optimizer/CodeGen/TBAABuilder.cpp

## Purpose
This file defines `fir::TBAABuilder`, the helper that attaches LLVM dialect TBAA tags to memory-accessing operations during FIR codegen. It creates conservative access tags for box, data, and mixed descriptor/data accesses.

## Important APIs/Data Structures
The main APIs are `getAccessTag`, `getAnyBoxAccessTag`, `getBoxAccessTag`, `getAnyDataAccessTag`, `getDataAccessTag`, `getAnyAccessTag`, and `attachTBAATag`. It stores tag attributes in `tagsMap` keyed by base descriptor, access descriptor, and offset. Command-line options include `disable-tbaa`, `per-function-tbaa-trees`, and `tbaa-attach-tag-max`.

## Control Flow
Construction enables TBAA only when requested and not globally disabled. `attachTBAATag` finds the surrounding `LLVMFuncOp`, applies the optional attachment limit, selects a conservative tag based on the FIR base type, and writes `tbaa` metadata through `AliasAnalysisOpInterface`.

## Dependencies
The file depends on FIR type helpers, LLVM dialect alias analysis operations and TBAA attributes, LLVM command-line support, and the `TBAABuilder.h` definitions for tree storage.

## Integration Points
`LLVMTypeConverter::attachTBAATag` delegates to this builder. FIR-to-LLVM lowering patterns use it when lowering loads, stores, and other memory accesses. It relies on function-scoped or unified TBAA trees selected by the constructor and command-line flags.

## Risks
The implementation is intentionally conservative: `getBoxAccessTag` and `getDataAccessTag` currently return broad "any" tags. Records with descriptor members get an any-access tag because data and descriptor members may alias. Comments warn that per-function trees interact poorly with MLIR inlining and alias tags created earlier.

## Test/Build Signals
Build signals include LLVM dialect TBAA attribute availability. Tests should check that TBAA tags are absent when disabled, limited by `tbaa-attach-tag-max`, and attached as box/data/any tags for representative FIR base types after codegen lowering.
