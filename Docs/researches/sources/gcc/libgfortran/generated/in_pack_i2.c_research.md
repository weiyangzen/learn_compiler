# Research: sources/gcc/libgfortran/generated/in_pack_i2.c
## Purpose
This generated helper implements `internal_pack_2`, repacking `INTEGER(2)` descriptor data into contiguous storage when required by downstream runtime code.

## Important APIs/data structures
The source descriptor is `gfc_array_i2` and the return type is `GFC_INTEGER_2 *`. The implementation uses `index_type` arrays for counters, extents, and strides, plus `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_EXTENT`, and `xmallocarray`. The `packed` flag determines whether a new buffer is needed.

## Control flow
The function first walks all dimensions to compute `ssize` and test contiguity. If it encounters an empty extent or every stride matches dense layout expectations, it returns `source->base_addr`. Otherwise it allocates a packed destination and copies elements in logical array order using a single loop with multidimensional counter rollover rather than explicit nested loops.

## Dependencies
The file includes `libgfortran.h` and is guarded by `HAVE_GFC_INTEGER_2`. It relies on libgfortran’s descriptor macros and allocation facilities.

## Integration points
`internal_pack_2` is called by libgfortran paths that need a packed `INTEGER(2)` temporary but only have a descriptor with arbitrary strides. It provides a standard helper contract shared with the other generated `in_pack_*` files.

## Risks
The helper may return an alias of the original storage, so the caller must track ownership correctly. Empty arrays bypass allocation entirely. Because the file performs no validation beyond descriptor traversal, incorrect stride metadata can produce subtle reordering bugs.

## Test/build signals
There are no self-tests in the source. The key build signal is `HAVE_GFC_INTEGER_2`; if that macro is unset, this specialization is excluded from the library.
