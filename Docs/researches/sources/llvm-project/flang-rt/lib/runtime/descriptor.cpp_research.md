# Research: sources/llvm-project/flang-rt/lib/runtime/descriptor.cpp

## Purpose
Implements the runtime `Descriptor` and `DescriptorAddendum` operations that back Fortran entities, including establishment, allocation, deallocation/destruction integration, pointer sections, mold application, element indexing, and diagnostic dumps.

## Important APIs/data structures
Defines `Descriptor::Establish` overloads for raw type codes, type category/kind, character, and derived types; `Descriptor::Create`; `SizeInBytes`; `Elements`; `Allocate`; `SetByteStrides`; `Destroy`; subscript helpers; `EstablishPointerSection`; `ApplyMold`; `Dump`; and `DescriptorAddendum` copy/size/dump operations. Data structures include ISO CFI descriptors, `Dimension`, addenda, allocator indices, and derived type metadata.

## Control flow
Establishment validates or constructs CFI descriptor state and initializes optional addenda. Allocation computes total bytes, maps the allocator index to an allocator, handles zero-size allocation policy, stores the base address, and sets byte strides. Pointer-section establishment copies source descriptor state, adjusts rank for scalar subscripts, calls `CFI_section`, and copies addendum metadata. Destruction delegates derived cleanup before deallocation.

## Dependencies
Uses ISO Fortran C descriptor utilities, allocator registry, derived lifecycle support, environment policy, memory/stat/terminator/type-info helpers, type-kind mapping, and C library assert/stdlib/string facilities.

## Integration points
Descriptors are the central runtime representation used by assignment, I/O, derived lifecycle, character intrinsics, reductions, and allocation APIs. `Descriptor::Destroy` links generic descriptor cleanup to derived component destruction.

## Risks
Descriptor size calculations must match compiler-allocated storage. Zero-byte allocation policy affects association semantics. Pointer sections must preserve addenda and allocator indices. Applying a mold to polymorphic descriptors must copy dynamic type and LEN parameters correctly.

## Test/build signals
Tests should cover establishment overloads, zero-sized allocation, allocator registry selection, pointer sections with rank reduction, derived addenda with LEN parameters, dump diagnostics, and destruction of derived descriptors. No local build or test was run for this research note.
