# Research: sources/llvm-project/flang/lib/Optimizer/Builder/MutableBox.cpp

## Purpose

This file implements utilities for reading, writing, allocating, deallocating, associating, and synchronizing `fir::MutableBoxValue` entities. Mutable boxes represent Fortran pointers and allocatables whose address, bounds, extents, and length parameters can change during execution. The implementation supports two representations: a single in-memory `fir.box`, or separate local variables for mutable properties when that is more optimizable.

## Important APIs/data structures

Key public factory APIs include `createUnallocatedBox`, `createTempMutableBox`, `genMutableBoxRead`, `genIsAllocatedOrAssociatedTest`, `genFreememIfAllocated`, `associateMutableBox`, `associateMutableBoxWithRemap`, `disassociateMutableBox`, `genInlinedAllocation`, `genFreemem`, `genReallocIfNeeded`, `finalizeRealloc`, `getMutableIRBox`, `syncMutableBoxFromIRBox`, `genNullBoxStorage`, and `getAndEstablishBoxStorage`.

The main internal abstractions are `MutablePropertyReader` and `MutablePropertyWriter`. The reader extracts base addresses, shapes, lower bounds, and character lengths either from an IR box or from mutable property variables. The writer updates the mutable representation, stores a newly created `fir.box`, synchronizes the two representations, or sets an unallocated/disassociated state.

The implementation builds FIR operations such as `fir::EmboxOp`, `fir::ReboxOp`, `fir::BoxAddrOp`, `fir::BoxDimsOp`, `fir::AllocMemOp`, `fir::FreeMemOp`, `fir::StoreOp`, `fir::LoadOp`, `fir::ShapeOp`, and `fir::ShapeShiftOp`.

## Control flow

`createNewFirBox` is the central box-construction helper. It normalizes scalar versus array shape, lower-bound handling, character length operands, unlimited polymorphic character cases, volatility, and optional type descriptors before creating an `fir.embox`.

Reads first decide whether a value must remain boxed through `readToBoxValue`. Polymorphic, assumed-rank, unlimited polymorphic, and potentially non-contiguous pointer cases stay as `fir::BoxValue`; contiguous allocatables and scalars are reified into address/shape/length extended values.

Association routines dispatch on the right-hand side `fir::ExtendedValue` variant. They update direct mutable properties for unboxed, character, array, and polymorphic values, or rebox an existing `fir.box` when preserving descriptor-level information is required. Remapped pointer association computes new extents from lower and upper bounds and may cast the base address to a new sequence type.

Allocation paths compute safe extents and character lengths, emit `fir.allocmem`, initialize derived-type storage through the runtime when needed, and update the mutable box. Reallocation emits nested `fir.if` logic: test whether the old address is allocated, compare old and requested shape/length properties, allocate replacement storage only when needed, expose the selected storage to an optional handler, and later `finalizeRealloc` frees old storage and commits the descriptor update.

## Dependencies

This file depends on FIR builder helpers, character helpers, runtime derived-type initialization, runtime fatal user errors, FIR attrs/ops/support, and fatal error utilities. It intentionally does not use the descriptor runtime for the core mutable-property operations except when derived-type initialization/nullification or user error reporting is needed.

## Integration points

The file is a core bridge between Fortran semantic entities and FIR descriptor IR. Assignment lowering, pointer assignment, allocation lowering, runtime calls that require descriptor addresses, and polymorphic handling all rely on these helpers. `getMutableIRBox` and `syncMutableBoxFromIRBox` are integration boundaries for calls that need the descriptor to be the single source of truth.

## Risks

Several derived-type length-parameter cases are still `TODO`, so allocations or pointer updates involving such types may fail if routed here. Descriptor/property synchronization must be correctly placed around calls; otherwise local property variables and the stored `fir.box` can diverge. Reallocation is sensitive to Fortran allocation-on-assignment rules, lower-bound preservation, character length semantics, and correct freeing of old storage. Polymorphic disassociation must reset dynamic type correctly, which is why derived nullification has a special runtime path.

## Test/build signals

Important tests include allocatable allocation/deallocation, pointer association and remapping, automatic allocation on assignment, character deferred length allocation, lower-bound preservation across reallocation, scalar RHS assignment to array allocatables, derived-type initialization during allocation, polymorphic nullification, and descriptor sync around runtime calls. Build signals include C++ compilation against FIR op APIs and MLIR verifier coverage for generated `fir.embox`, `fir.rebox`, and nested `fir.if` regions.
