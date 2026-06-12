# Research: sources/gcc/libgfortran/generated/in_pack_c4.c
## Purpose
This file implements `internal_pack_c4`, the `COMPLEX(4)` specialization of libgfortran’s array-repacking helper for converting strided descriptors into contiguous buffers.

## Important APIs/data structures
It works on `gfc_array_c4` descriptors and returns a `GFC_COMPLEX_4 *`. Core metadata comes from `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_STRIDE`, and `GFC_DESCRIPTOR_EXTENT`, with `index_type` arrays tracking counters, extents, and strides during the copy. Memory allocation is deferred to `xmallocarray` when the source is not already packed.

## Control flow
The routine computes `ssize` and checks contiguity by walking each descriptor dimension. If it sees an empty dimension or finds that every stride matches the expected dense layout, it returns the original base pointer. Otherwise it allocates a destination block and performs an odometer-driven copy: advance along the first dimension, then rewind and increment higher dimensions when counters hit their extents until every logical element has been emitted.

## Dependencies
The file includes `libgfortran.h` and is compiled only when `HAVE_GFC_COMPLEX_4` is defined. It assumes the standard libgfortran descriptor ABI and allocator behavior.

## Integration points
`internal_pack_c4` feeds runtime code paths that require contiguous `COMPLEX(4)` data, such as intrinsic helpers or argument marshalling. It preserves the original descriptor and exposes either that original storage or a temporary packed copy.

## Risks
The mixed ownership contract is the main integration risk. Because empty extents are treated as “already packed,” callers need consistent conventions for zero-sized arrays. The file also inherits the family-wide TODO about not having a dedicated temporary-detection signal after stride-zero handling was removed upstream.

## Test/build signals
There are no local tests or assertions beyond normal traversal behavior. The compile guard `HAVE_GFC_COMPLEX_4` determines whether this specialization is present in a target runtime build.
