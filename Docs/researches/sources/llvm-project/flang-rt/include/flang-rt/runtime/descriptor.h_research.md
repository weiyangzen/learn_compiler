# Research: sources/llvm-project/flang-rt/include/flang-rt/runtime/descriptor.h

## Purpose

`descriptor.h` defines Flang's internal C++ view of Fortran descriptors, extending the standard `CFI_cdesc_t` representation with helpers for dimensions, addenda, allocation, indexing, contiguity, and static descriptor storage.

## Important APIs/Data Structures

- `Dimension` wraps `CFI_dim_t` bounds, extent, and byte stride operations.
- `DescriptorAddendum` stores derived-type metadata and LEN type parameter values after the dimension array.
- `Descriptor` wraps `ISO::CFI_cdesc_t` and provides `Establish`, `Create`, element addressing, subscript conversion, allocation/deallocation, addendum access, contiguity checks, pointer-section establishment, mold application, and allocator-index helpers.
- `DescriptorIterator<RANK>` provides lightweight specialized element iteration.
- `StaticDescriptor<MAX_RANK, ADDENDUM, MAX_LEN_PARMS>` supplies fixed storage for descriptors with known maximum shape.

## Control Flow

Descriptors are established with type, rank, extents, attributes, addendum needs, and allocator index. Element access converts subscripts to byte offsets using dimension metadata. Allocation computes element count and strides; deallocation frees through either `std::free` or `allocatorRegistry`. Iterators advance rank-specific subscript state, while static descriptors reinterpret local storage as a descriptor and validate its size.

## Dependencies

It depends on runtime memory helpers, type codes, allocator registry, ISO Fortran binding wrappers, optional support, descriptor constants, derived-type metadata, and C library facilities.

## Integration Points

Nearly every nontrivial runtime feature uses descriptors: dummy arguments, pointers, allocatables, array constructors, I/O descriptors, derived-type lifetime helpers, and C interoperability. It is also tied to compiler-generated descriptor layouts and ABI constants.

## Risks

This header is ABI-critical. Descriptor size, addendum placement, rank bounds, allocator-index bits, and CFI compatibility must remain stable. Incorrect strides or shape calculations can corrupt memory or mis-handle noncontiguous arrays.

## Test/Build Signals

Signals include static assertions against CFI layout, descriptor creation/allocation/deallocation tests, contiguity and fixed-stride tests, pointer-section tests, derived-type addendum tests, and host/device builds respecting allocator mapping.
