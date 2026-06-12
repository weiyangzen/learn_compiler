# Research: sources/llvm-project/flang/lib/Optimizer/Transforms/MIFOpConversion.cpp

## Purpose

This file implements the MIF operation conversion pass for Flang FIR. It lowers operations from the `mif` dialect, mainly coarray and multi-image Fortran constructs, into FIR calls to PRIF runtime entry points and selected Fortran runtime callback registration APIs. The pass is module scoped because it creates runtime declarations, type information, globals for coarray handles, and wrapper functions used across operations in the module.

## Important APIs and data structures

The pass class is `MIFOpConversion`, derived from `fir::impl::MIFOpConversionBase`. Public pattern population is exposed through `mif::populateMIFOpConversionPatterns`.

Key helper routines include `getPRIFProcName`, `getPRIFStatType`, `getPRIFErrmsgType`, `genBoxedSequenceType`, `getCoarrayHandleType`, `getCoarrayHandle`, `storeCoarrayHandle`, `computeElementByteSize`, `getSizeInBytes`, `genErrmsgPRIF`, `genStatPRIF`, `genPRIFStopErrorStop`, and `genTerminationOperationWrapper`.

The conversion patterns cover `mif::InitOp`, `ThisImageOp`, `NumImagesOp`, `SyncAllOp`, `SyncImagesOp`, `SyncMemoryOp`, `SyncTeamOp`, collective operations such as `CoBroadcastOp`, `CoMaxOp`, `CoMinOp`, `CoSumOp`, team operations such as `FormTeamOp`, `ChangeTeamOp`, `GetTeamOp`, `TeamNumberOp`, and coarray allocation and deallocation.

The file uses `fir::FirOpBuilder`, `fir::runtime::createArguments`, `fir::LLVMTypeConverter`, `mlir::DataLayout`, `fir::TypeInfoOp`, `fir::GlobalOp`, `fir::BoxType`, `fir::SequenceType`, and the `mif` dialect operation classes.

## Control flow

`MIFOpConversion::runOnOperation` requires a `mlir::ModuleOp`, fetches or creates the module data layout, builds an LLVM type converter, populates rewrite patterns, marks FIR and control-flow dialects legal, and applies partial conversion.

Most patterns follow the same flow: create a FIR builder at the matched operation, derive PRIF function type, create or reference the runtime function, adapt optional arguments with FIR absent values, emit a `fir.call`, and replace the original MIF operation.

`mif.init` additionally creates wrappers for STOP, ERROR STOP, and FAIL IMAGE, registers them with Fortran runtime callback functions, then calls `prif_init` and replaces the op with the loaded initialization status.

`mif.change_team` is structurally different. It emits `prif_change_team`, splits the current block after the operation, inlines the operation region before the continuation block, branches into the inlined region, replaces the region terminator `mif.end_team` with a `prif_end_team` call and branch, then erases the wrapper op.

Coarray allocation computes byte size, creates a PRIF coarray handle record type and boxed handle, passes cobounds and optional status/error arguments to `prif_allocate_coarray`, stores the handle in a generated global keyed by the unique coarray name, and replaces the allocation op with the call. Deallocation recovers the handle global and calls `prif_deallocate_coarray`.

## Dependencies

The file depends on Flang FIR, MIF, HLFIR, FIR builder, runtime builder, mutable box, data layout, internal-name helpers, and the PRIF naming conventions. It also relies on MLIR dialect conversion, control-flow ops, greedy pattern infrastructure, and runtime stop callback declarations. Data layout is required for derived and character byte-size computation during coarray allocation.

## Integration points

This pass is registered through generated pass definitions in `Passes.h.inc` and is intended to run after MIF operations have been introduced but before code generation expects ordinary FIR/runtime-call forms. It creates runtime function declarations using PRIF names, interoperates with the Fortran runtime by registering termination callbacks, and stores coarray handles in module globals so later deallocation can find them.

The exported `populateMIFOpConversionPatterns` API lets other conversion pipelines reuse the same patterns with a provided type converter and data layout.

## Risks

Several paths are incomplete or intentionally conservative. `mif.this_image` with a coarray argument is still a TODO. `getSizeInBytes` emits errors for non-constant sequence shapes and unsupported types. Correctness depends on unique coarray names being available; missing names produce an error and a null value. Coarray handle globals and type-info generation must stay consistent with PRIF runtime expectations. `mif.change_team` assumes the last block terminator is `mif::EndTeamOp` and treats absence as a fatal internal error.

Runtime signatures are manually assembled, so drift between PRIF ABI and these MLIR function types would be high impact. Optional `errmsg` handling also depends on exactly one of the normal or allocatable PRIF arguments being populated.

## Test and build signals

Useful signals include `flang-new -fc1` or FIR-opt pipeline tests that check MIF ops are removed, PRIF call names and signatures are emitted, callback wrappers are generated once, and `change_team` regions become CFG branches around PRIF calls. Coarray allocation tests should cover scalar, sequence, derived, character, boxed, and error cases. Build coverage depends on `Passes.h.inc`, the MIF dialect headers, runtime entry name availability, and data layout support.
