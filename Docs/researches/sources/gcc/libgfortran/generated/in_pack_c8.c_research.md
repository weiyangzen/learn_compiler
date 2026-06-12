# Research: sources/gcc/libgfortran/generated/in_pack_c8.c
## Purpose
This generated file implements `internal_pack_c8`, the contiguous-packing helper for `COMPLEX(8)` array descriptors.

## Important APIs/data structures
The function consumes `gfc_array_c8 *source` and may return either the original `GFC_COMPLEX_8 *` base pointer or a newly allocated packed buffer. It depends on `index_type` arrays for counts, extents, and strides, and on `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_EXTENT`, and `xmallocarray`.

## Control flow
It begins by scanning the descriptor dimensions to compute the total logical size and determine whether the source is already packed. Any non-positive extent exits the scan early and causes the base pointer to be returned; fully contiguous layouts do the same. When repacking is required, the function allocates a `ssize`-element buffer and copies elements in logical array order using a generalized nested-loop simulation implemented with `count[]` rollover.

## Dependencies
The code includes `libgfortran.h` and is compiled only when `HAVE_GFC_COMPLEX_8` is available. Its behavior is otherwise driven entirely by libgfortran descriptor macros.

## Integration points
This helper slots into the generic `internal_pack_*` family used by libgfortran whenever a dense `COMPLEX(8)` buffer is needed. It allows higher-level runtime code to stay descriptor-oriented until a packed view is actually necessary.

## Risks
Callers must know whether the returned pointer aliases source storage or owns a temporary. The packed test is simple stride equality, so any future descriptor feature that represents temporaries differently could require updates. Corrupt extents or strides would directly affect traversal correctness because the helper does no defensive validation.

## Test/build signals
There are no in-file tests. Build inclusion is controlled by `HAVE_GFC_COMPLEX_8`, and successful compilation verifies that the target runtime exposes the corresponding complex kind.
