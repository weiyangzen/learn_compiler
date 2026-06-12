# Research: sources/gcc/libgfortran/generated/in_pack_r17.c
## Purpose
This generated helper implements `internal_pack_r17`, repacking `REAL(17)` arrays into a dense temporary buffer when their descriptors are not already contiguous.

## Important APIs/data structures
It operates on `gfc_array_r17` descriptors and returns `GFC_REAL_17 *`. The function uses `index_type` arrays for counters, extents, and strides, along with `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_EXTENT`, and `xmallocarray` to inspect descriptor layout and allocate storage.

## Control flow
The function computes the logical size `ssize` and compares actual strides against the expected packed layout. If an extent is non-positive or the array is already packed, it returns the original base address. Otherwise it allocates a new buffer and copies each element in logical order using a generalized counter-based walk that handles multidimensional rollover explicitly.

## Dependencies
The file includes `libgfortran.h` and is compiled only when `HAVE_GFC_REAL_17` is defined. It depends on the libgfortran descriptor ABI and allocator.

## Integration points
This helper supports runtime subsystems that need packed `REAL(17)` storage while preserving the original descriptor view. It fits the same integration contract as the rest of the generated `internal_pack_*` family.

## Risks
The alias-or-own return contract can cause cleanup bugs if ignored. The packed test is based only on stride equality, and the file’s TODO notes that older explicit temporary detection no longer exists. Any corrupted descriptor metadata would drive incorrect traversal with no local safeguards.

## Test/build signals
There are no direct tests in the file. Inclusion in a build depends on `HAVE_GFC_REAL_17`, which is the clearest build-time indicator for this specialization.
