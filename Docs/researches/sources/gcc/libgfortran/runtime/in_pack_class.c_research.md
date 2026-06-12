# Research: sources/gcc/libgfortran/runtime/in_pack_class.c

## Purpose
Repacks polymorphic/class arrays into contiguous temporary storage while preserving dynamic-type copy semantics through a vtable-provided element copy routine.

## Important APIs/data structures
- `internal_pack_class(gfc_class_array_t *dest_class, gfc_class_array_t *source_class, const size_t size_class, const int attr)`.
- Descriptor state is carried through `gfc_class_array_t` and cast `gfc_array_void *`.
- `attr` bit 0 indicates whether `_len` is present in the class object layout.
- The dynamic copy function is retrieved from `gfc_vtype_generic_t *_vptr` and its `_copy` slot.

## Control flow
- The function first copies the class header/object metadata with `memcpy` so destination bookkeeping matches the source.
- If the source has no data, it returns immediately.
- It computes rank, extents, and strides; if the source is already contiguous, it returns without allocating.
- For non-contiguous arrays it rewrites the destination descriptor as a packed rank-preserving array with lower bounds forced to 1, allocates contiguous storage, resolves the dynamic-type copy callback from the class vtable, and walks the source descriptor with a manual counter to copy each element into packed order.

## Dependencies
- Includes `libgfortran.h` and `<string.h>`.
- Uses runtime allocation helper `xmallocarray` and descriptor macros extensively.
- Depends on the compiler-defined class object layout and vtable contents.

## Integration points
- Supports argument repacking and temporary creation for polymorphic arrays where plain byte copies are insufficient.
- Pairs with `internal_unpack_class` for restoring packed temporaries back into destination descriptors.

## Risks
- The vtable pointer arithmetic is layout-sensitive: `size_class`, optional `_len`, and trailing `_vptr` must match front-end object layout exactly.
- If callers assume a packed temporary was always allocated, the early return on already packed input can be surprising because source and destination descriptors remain aliased.
- Dynamic `_copy` behavior may perform deep semantics; incorrect callbacks can corrupt type-specific state.

## Test/build signals
- Strong candidates are polymorphic array assignments and argument passing with strided/noncontiguous actual arguments.
- Tests should cover both already-contiguous and repacked cases, plus class types with and without length fields.
- No local compile-time guards appear, so correctness depends on ABI alignment with front-end generated class descriptors.
