# Research: sources/llvm-project/flang/include/flang/Optimizer/Builder/MutableBox.h

## Purpose
`MutableBox.h` declares factory helpers for manipulating `fir::MutableBoxValue`, the representation used for Fortran allocatable and pointer entities whose descriptor state can change. It covers unallocated box creation, association/disassociation, conditional reallocation, allocation/freeing, synchronization from IR boxes, descriptor reads, and allocation status tests.

## Important APIs/Data Structures
Key APIs include `createUnallocatedBox`, `createTempMutableBox`, `associateMutableBox`, `associateMutableBoxWithRemap`, `disassociateMutableBox`, `genReallocIfNeeded`, `finalizeRealloc`, `genFreememIfAllocated`, `genInlinedAllocation`, `genFreemem`, `syncMutableBoxFromIRBox`, `genMutableBoxRead`, `getMutableIRBox`, `genIsAllocatedOrAssociatedTest`, `genIsNotAllocatedOrAssociatedTest`, `genNullBoxStorage`, and `getAndEstablishBoxStorage`. `MutableBoxReallocation` records the new storage, old address, reallocation flag, and old-address allocation status. `ReallocStorageHandlerFunc` lets callers generate branch-specific work for newly selected storage.

## Control Flow
Mutable box workflows initialize a descriptor to unallocated/disassociated state, associate it with a target or allocation, read/update its FIR descriptor form, and later free or disassociate storage. Assignment to allocatable LHS can call `genReallocIfNeeded`, use the callback to populate branch-specific storage, then call `finalizeRealloc` to commit bounds and descriptor updates.

## Dependencies
The header depends on `BoxValue.h`, runtime allocator registry constants, LLVM `StringRef`, `FirOpBuilder`, `MutableBoxValue`, `ExtendedValue`, and MLIR value/type/location/range classes.

## Integration Points
This API sits between lowering of Fortran ALLOCATABLE/POINTER semantics, intrinsic assignment, runtime allocation calls, and descriptor construction. It is used by assignment lowering, temporary creation, pointer association, and runtime wrappers that need `fir.ref<fir.box<T>>`.

## Risks
Descriptor state and ownership are subtle: freeing storage without finalization, preserving lower bounds incorrectly, mishandling polymorphic dynamic type, or failing to sync after calls can corrupt Fortran semantics. Reallocation branch callbacks must not use stale storage or assume allocation occurred.

## Test/Build Signals
Tests should cover allocatable assignment reallocation, pointer remapping, deferred length parameters, polymorphic boxes, lower-bound preservation, allocate/deallocate status, and calls that mutate `fir.ref<fir.box>`. Runtime failures often show as leaks, double frees, wrong bounds, or missing finalization.
