# Research: sources/gcc/libgfortran/generated/in_pack_c16.c
## Purpose
This generated helper implements `internal_pack_c16`, repacking `COMPLEX(16)` arrays into contiguous temporary storage when their descriptors expose non-unit or non-canonical strides.

## Important APIs/data structures
The function accepts a `gfc_array_c16 *source` and returns `GFC_COMPLEX_16 *`. It uses `index_type` arrays for `count`, `extent`, and `stride`, plus descriptor helpers `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_STRIDE`, and `GFC_DESCRIPTOR_EXTENT`. `xmallocarray` is used only when the source layout is not already packed.

## Control flow
The routine scans every dimension to compute `ssize` and decide whether the source is already contiguous by comparing each stride with the expected running product. A non-positive extent terminates the scan and leaves `packed` true, which causes the original base address to be returned. If repacking is required, the function allocates a destination buffer and copies each logical element into it with a multidimensional odometer loop that advances along the first dimension and rewinds/bumps higher dimensions as counters roll over.

## Dependencies
The implementation includes `libgfortran.h` and is gated by `HAVE_GFC_COMPLEX_16`. It relies entirely on libgfortran’s descriptor ABI and memory allocator.

## Integration points
`internal_pack_c16` is a low-level runtime helper for intrinsic and I/O paths that need a packed `COMPLEX(16)` view. The returned pointer may alias the original descriptor storage, so the surrounding runtime must track whether a temporary allocation actually occurred.

## Risks
The alias-or-own dual behavior is the main contract hazard. Any future descriptor convention change that reintroduces unusual temporary layouts could invalidate the current packed test, as the file itself hints in its TODO comment. Negative or zero extents short-circuit the traversal logic, leaving empty-array semantics to higher layers.

## Test/build signals
There are no file-local tests. The compile guard `HAVE_GFC_COMPLEX_16` is the main build signal; if that macro is absent, this helper is omitted from the runtime.
