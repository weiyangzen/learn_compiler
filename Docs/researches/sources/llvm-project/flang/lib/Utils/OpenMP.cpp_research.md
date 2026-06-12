# Research: sources/llvm-project/flang/lib/Utils/OpenMP.cpp

## Purpose
Implements shared OpenMP lowering utilities for map-info creation, temporary mapping, outsider value handling in regions, and implicit default declare mapper generation.

## Important APIs/Data Structures
Key APIs are `createMapInfoOp`, `mapTemporaryValue`, `cloneOrMapRegionOutsiders`, and `getOrGenImplicitDefaultDeclareMapper`. Important data is MLIR values/locations, FIR boxes and temporaries, OpenMP map flags, block argument maps, and symbol references to generated mappers.

## Control Flow
Map-info creation computes base pointer/member metadata and emits `mlir::omp::MapInfoOp`. Temporary mapping creates storage with FIRBuilder, optionally boxes character/derived values, and returns an OpenMP map value. Region handling walks values used from outside a region and either clones defining operations or maps through provided callbacks/block arguments. Mapper generation emits or reuses an implicit mapper for derived types.

## Dependencies
Depends on Flang lowering expression conversion, FIRBuilder, FIR/HLFIR dialect types and ops, OpenMP dialect ops, directive common helpers, and MLIR region utilities.

## Integration Points
Integrated into OpenMP lowering for target/data mapping and declare mapper support. It bridges semantic/lowering values to OpenMP dialect operations consumed later by FIR/MLIR OpenMP transforms.

## Risks
Risks include incorrect base pointer mapping, mishandled character/box temporaries, illegal cloning of side-effecting operations into regions, duplicate mapper symbols, and lifetime mistakes for temporaries used by target regions.

## Test/Build Signals
Build signal is `FortranUtils` and OpenMP lowering consumers linking. Test signals are OpenMP map/target/declare-mapper FIR or MLIR checks and runtime-oriented lowering tests.
