# Research: sources/llvm-project/flang/include/flang/Lower/Allocatable.h

## Purpose
This header declares lowering helpers for allocatable and pointer entities, especially allocate/deallocate statements, mutable boxes, runtime deallocation, and descriptor association.

## Important APIs/Data Structures
Important APIs include `genAllocateStmt`, `genDeallocateStmt`, `genDeallocateBox`, `genDeallocateIfAllocated`, `createMutableBox`, `associateMutableBox`, `isWholeAllocatable`, `isWholePointer`, `getAssumedCharAllocatableOrPointerLen`, and `getTypeDescAddr`. It uses FIR `MutableBoxValue`, `ValueRange`, allocator registry constants, and semantic symbols/derived type specs.

## Control Flow
Allocate/deallocate statement lowering receives parser statements and an MLIR location, then emits FIR/runtime operations through `AbstractConverter`. Mutable boxes represent allocatable or pointer descriptors and can be initialized, associated with source expressions, or deallocated conditionally at lifetime end.

## Dependencies
The header depends on `AbstractConverter`, FIR mutable box builder utilities, runtime allocator constants, LLVM string refs, parser allocate/deallocate statements, and semantic symbols/types.

## Integration Points
Statement lowering calls these helpers for Fortran `ALLOCATE`, `DEALLOCATE`, pointer assignment, final cleanup, and descriptor manipulation. CUDA allocator selection can interact through allocator IDs also used by `CUDA.h`.

## Risks
Allocatable/pointer descriptor state is delicate: unallocated/disassociated initialization, dynamic type descriptors, lower bounds, assumed character length, and allocator choice must be correct. Deallocation must avoid double frees and preserve runtime status behavior.

## Test/Build Signals
Tests should cover allocate/deallocate with arrays, characters, derived types, type descriptors, `STAT`/`ERRMSG`, pointers, allocatables, lower bounds, and lifetime cleanup. Runtime tests should include allocated checks and allocator variants.
