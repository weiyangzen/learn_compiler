# Research: sources/gcc/libgfortran/intrinsics/unpack_generic.c

## Purpose
Implements the `UNPACK` intrinsic for vector-plus-mask-plus-field inputs, supporting both array `FIELD` and scalar `FIELD` forms with typed fast paths and generic fallbacks.

## Important APIs and Data Structures
- `unpack_bounds(...)`: centralizes shape/count validation.
- `unpack_internal(...)`: generic byte-oriented iterator.
- `unpack1(...)`: array-field form.
- `unpack0(...)`: scalar-field form using a temporary descriptor shell.
- `unpack1_char`, `unpack1_char4`, `unpack0_char`, `unpack0_char4`: character-specialized exports.
- Mask handling normalizes different logical kinds through `GFOR_POINTER_TO_L1`.

## Control Flow
The file optionally validates that the vector is long enough to cover the count of true mask elements and that field/return extents match the mask shape. Public entry points then try typed helpers selected by descriptor type tag or element size/alignment. If no fast path applies, `unpack_internal` allocates the result if needed, walks the mask/result coordinates, copies from the vector when the mask element is true, and otherwise copies from the field array or scalar-descriptor shell. The scalar-field form builds a zeroed temporary descriptor whose `base_addr` points at the scalar storage so the generic engine can reuse the same code path.

## Dependencies
- `libgfortran.h` for descriptor operations, `size0`, `count_0`, bounds helpers, type tags, alignment macros, and typed helper declarations.
- `assert.h` and `string.h`.

## Integration Points
The runtime depends on the frontend to supply descriptors with consistent element sizes and to route scalar vs. array `FIELD` forms to the right symbol. The file also integrates with generic logical representation code by normalizing arbitrary logical kinds to a byte-addressable truth view.

## Risks
- Type-size dispatch has the same descriptor-kind limitation documented in `spread_generic.c`, especially for same-size floating kinds.
- The generic iterator assumes mask, field, and result descriptor metadata are coherent; bad strides will produce silent corruption.
- Scalar field handling reuses a minimal descriptor shell, so any future logic that expects full descriptor metadata could break this path.

## Test/Build Signals
Important signals include bounds-check diagnostics, true-mask count vs. vector length validation, scalar vs. array `FIELD` behavior, mixed logical kind masks, and alignment-triggered fallback from specialized helpers to the generic iterator.
