# Research: sources/llvm-project/flang/include/flang/Utils/OpenMP.h

## Purpose
Declares higher-level OpenMP MLIR construction utilities used by Flang lowering, especially map-info generation and target-region outsider handling.

## Important APIs/Data Structures
APIs include `createMapInfoOp`, `mapTemporaryValue`, `cloneOrMapRegionOutsiders`, and `getOrGenImplicitDefaultDeclareMapper`. `RecordMemberMapperMangler` is a callback type for mapper ID mangling. The declarations involve `fir::FirOpBuilder`, `fir::RecordType`, `mlir::omp::MapInfoOp`, `TargetOp`, map flags, capture kinds, bounds, members, and mapper IDs.

## Control Flow
Implementation is elsewhere. Intended flow is to build `omp.map.info` ops, create temporary storage for non-addressable values mapped into target regions, clone memory-effect-free outsider values when possible, otherwise map them, and generate implicit default declare mappers for records.

## Dependencies
Depends on MLIR OpenMP dialect and forward-declared FIR builder/record types.

## Integration Points
Used by OpenMP lowering for target regions, mapping clauses, temporary values, and derived-type/record mapper generation.

## Risks
Mapping semantics are sensitive to capture kind, partial maps, member indices, and mapper identity. Incorrect outsider cloning versus mapping can change data movement or region legality.

## Test/Build Signals
OpenMP lowering tests should verify generated `omp.map.info`, temporary-value mapping, target-region external value handling, partial maps, and implicit default mappers for record members.
