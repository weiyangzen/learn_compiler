# Research: sources/gcc/libgfortran/runtime/in_unpack_class.c

## Purpose
Copies data from a packed polymorphic/class temporary back into a possibly strided destination class array, using the dynamic-type copy callback and freeing the packed source buffer afterward.

## Important APIs/data structures
- `internal_unpack_class(gfc_class_array_t *dest_class, gfc_class_array_t *source_class, const size_t size_class, const int attr)`.
- Uses the same class-layout assumptions and `attr` bit convention as `internal_pack_class`.
- Destination traversal is driven by `gfc_array_void` descriptor rank, extents, and strides.
- Dynamic copy semantics again come from `gfc_vtype_generic_t->_copy`.

## Control flow
- The function returns early if source or destination class descriptors are missing or have null data.
- It analyzes the destination descriptor to detect a contiguous case via stride progression.
- The copy callback is recovered from the class vtable embedded in `source_class`.
- If the destination is contiguous, it performs a simple linear loop over element count.
- Otherwise it walks the destination descriptor with a multidimensional counter, copying from the linear packed source into strided locations.
- It always frees `src_arr->base_addr` once unpacking is complete.

## Dependencies
- Includes `libgfortran.h` and `<string.h>`.
- Depends on the same descriptor macros, vtable layout, and allocation/free conventions as the class pack helper.

## Integration points
- Completes the pack/unpack cycle for class arrays after a contiguous temporary has been consumed by some runtime or generated call path.
- The unconditional `free` means callers should pass only temporary packed storage, not original array data.

## Risks
- The source buffer ownership convention is strict; passing original storage instead of a temporary would cause invalid free.
- As in the packing helper, vtable-pointer arithmetic must match front-end class object layout exactly.
- The copy callback may perform nontrivial semantics, so copy ordering and aliasing assumptions matter.

## Test/build signals
- Needs integration tests with noncontiguous polymorphic destinations and dynamic-type copy hooks.
- Contiguous and strided destinations should both be covered, along with empty arrays and null/optional data cases.
- The source-freeing behavior is a key regression target.
