# Research: sources/llvm-project/flang/include/flang/Optimizer/Dialect/MIF/MIFOps.td

## Purpose
This TableGen file defines operations for the Multi-Image Fortran dialect. The operations model Fortran coarray and multi-image semantics: initialization, image queries, image-control synchronization statements, collectives, team management, and coarray allocation/deallocation.

## Important APIs/Data Structures
- Base classes: `mif_Op` binds operations to `MIFDialect`; `region_Op` adds recursive speculation and recursive memory effects for region-carrying MIF ops.
- Initialization/query ops: `mif.init`, `mif.num_images`, and `mif.this_image` return image/team information using integer and FIR box/reference operands.
- Synchronization ops: `mif.sync_all`, `mif.sync_images`, `mif.sync_memory`, and `mif.sync_team` model Fortran image-control statements with optional `stat` and `errmsg` operands.
- Collective ops: `mif.co_broadcast`, `mif.co_max`, `mif.co_min`, and `mif.co_sum` operate on `fir.box` data and optional result/stat/error operands, with memory write effects.
- Team ops: `mif.form_team`, `mif.change_team`, `mif.end_team`, `mif.get_team`, and `mif.team_number` model team creation, scoped team changes, team query, and construct termination.
- Allocation ops: `mif.alloc_coarray` and `mif.dealloc_coarray` model collective coarray allocation/deallocation with FIR references, boxed cobounds, stat, errmsg, and allocation/free memory effects.

## Control Flow
Most operations are single-operation statements with optional segmented operands and declarative assembly formats. `mif.change_team` owns a region with at least one block and is terminated by `mif.end_team`; the region body has custom parsing/printing through `custom<ChangeTeamOpBody>`. Synchronization operations deliberately omit MLIR memory effects so analyses treat image-control segment boundaries conservatively.

## Dependencies
The file includes `MIFDialect.td`, `FIRTypes.td`, `FIRAttr.td`, and MLIR builtin attributes. It uses FIR constraints such as `AnyRefOrBoxType`, `AnyReferenceLike`, `fir_BoxType`, `fir_ReferenceType`, `AnyBoxedArray`, and `AnyIntegerType`. It uses MLIR traits such as `AttrSizedOperandSegments`, `MemoryEffects`, `Terminator`, `ParentOneOf`, `RecursivelySpeculatable`, and `RecursiveMemoryEffects`.

## Integration Points
The generated op classes are included by `MIFOps.h` and consumed by future lowering, verification, parser/printer, and optimization code for coarray features. MIF integrates directly with FIR because descriptors, coarrays, team variables, stat variables, and errmsg values are represented with FIR types. The synchronization semantics provide ordering boundaries for multi-image execution and must coordinate with later runtime or LLVM lowering.

## Risks
The file documents conservative modeling of synchronization by omitting memory effects; adding ordinary effects could make analyses reorder across Fortran segment boundaries incorrectly. Optional operand segment order and custom assembly are fragile textual IR contracts. `mif.change_team` currently lacks coarray association list support by design; users must not assume that part of the Fortran construct is represented yet. Verifiers are declared for several ops, so generated APIs must stay synchronized with implementation.

## Test/Build Signals
Build signals include successful TableGen generation of `MIFOps.h.inc` and `MIFOps.cpp.inc`, plus compilation of verifier and parser/printer code. Behavioral tests should cover textual syntax for optional operands, verifier diagnostics for `num_images`, `this_image`, `sync_images`, collectives, and `alloc_coarray`, region parsing/printing for `change_team`/`end_team`, and lowering tests that preserve synchronization ordering and coarray allocation semantics.
