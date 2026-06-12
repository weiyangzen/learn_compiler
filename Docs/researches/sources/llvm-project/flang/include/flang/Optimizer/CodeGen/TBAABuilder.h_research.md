# Research: sources/llvm-project/flang/include/flang/Optimizer/CodeGen/TBAABuilder.h

## Purpose

`TBAABuilder.h` declares Flang's Type-Based Alias Analysis metadata builder for FIR-to-LLVM lowering. It maps FIR memory-access categories to LLVM dialect TBAA metadata and attaches `llvm.tbaa` tags.

## Important APIs and Data Structures

`TBAABuilder` exposes a constructor with `applyTBAA` and `forceUnifiedTree` flags and `attachTBAATag`. Private helpers create or retrieve access tags for box, data, and any-access categories. State includes `enableTBAA`, `tagAttachmentCounter`, `typeDescMap`, `tagsMap`, and `TBAAForrest trees`.

## Control Flow

During type conversion and memory-op lowering, clients request tags using FIR base/access types and an LLVM `GEPOp`. The builder selects conservative box or data tags, caches unique tag tuples, and attaches the resulting attribute if enabled.

## Dependencies

It depends on `flang/Optimizer/Analysis/TBAAForest.h` and MLIR LLVM dialect types and alias-analysis operation interfaces.

## Integration Points

`LLVMTypeConverter` owns a `TBAABuilder` and relays tag attachment from conversion patterns. Additional tags may be added before CodeGen by `AddAliasTags.cpp`, per the file comments.

## Risks

TBAA is correctness-sensitive. Fortran storage association can alias different apparent types, so the design uses conservative data tags. Descriptor layout offsets and assumed-rank handling must be conservative. Incorrectly distinguishing aliases can lead to optimizer miscompiles.

## Test/Build Signals

Build signals include successful use of LLVM TBAA attributes and forest support. Test signals include FIR-to-LLVM output with expected TBAA metadata when enabled, no metadata when disabled, and alias-sensitive optimization tests involving descriptors, data accesses, and storage association.
