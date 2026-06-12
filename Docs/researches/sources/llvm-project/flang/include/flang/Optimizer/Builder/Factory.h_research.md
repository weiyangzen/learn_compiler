# Research: sources/llvm-project/flang/include/flang/Optimizer/Builder/Factory.h

## Purpose
`Factory.h` contains generic builder templates for code patterns needed in transformation passes where original front-end lowering information is unavailable. Its main responsibilities are character copy expansion, shape/origin extraction, and index normalization for array coordinate operations.

## Important APIs/Data Structures
`attrFortranArrayOffsets()` returns the `"Fortran.offsets"` attribute name. `genCharacterCopy` emits FIR for character assignment/copy, choosing load/store, truncating loops, or pad-with-space loops based on available lengths and character kinds. `getExtents` and `getOrigins` inspect `fir.shape`, `fir.shape_shift`, and `fir.shift`. `originateIndices` converts normalized zero-based array indices to the dynamic one-based or shifted origin required by `fir.array_coor`, preserving trailing component path indices.

## Control Flow
For character copying, the function first checks whether both lengths are compile-time equal and can use a direct load/store. If the source is statically at least as long as the destination, it emits a loop over the destination length and copies/truncates. Otherwise it emits a loop over the destination length with an inner `fir.if` that copies source characters while in range and stores blanks after the source length. Index origination either adds one for plain shapes or adds extracted dynamic origins for shifted shapes.

## Dependencies
The header depends on FIR ops/types, MLIR func ops, and LLVM iterator utilities. It directly uses `fir::LoadOp`, `StoreOp`, `DoLoopOp`, `ConvertOp`, `CoordinateOp`, `StringLitOp`, `ShapeOp`, `ShapeShiftOp`, `ShiftOp`, and MLIR arith operations.

## Integration Points
These helpers are used by FIR transformation code that lowers array and character operations after front-end context has been erased. `originateIndices` connects normalized array_fetch/array_update indexing to `fir.array_coor` expectations.

## Risks
Character copy semantics are easy to break for kind conversion, dynamic lengths, truncation, and blank padding. The helper assumes pointer element types are FIR character references. `originateIndices` relies on shape op provenance and sequence rank consistency; bad shape values can trip assertions or generate wrong coordinates.

## Test/Build Signals
Tests should inspect FIR for character assignment with equal length, truncation, padding, dynamic length, and character kind conversion. Array coordinate tests should verify lower-bound handling for `fir.shape`, `fir.shape_shift`, and component paths. Build failures would usually be template or FIR op API mismatches.
