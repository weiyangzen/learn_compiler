# Research: sources/gcc/libgfortran/runtime/convert_char.c

## Purpose
Implements runtime conversion helpers between 1-byte and 4-byte Fortran character kinds, allocating destination buffers and preserving element count semantics.

## Important APIs/data structures
- `convert_char1_to_char4(gfc_char4_t **dst, gfc_charlen_type len, const unsigned char *src)`.
- `convert_char4_to_char1(unsigned char **dst, gfc_charlen_type len, const gfc_char4_t *src)`.
- Uses `gfc_charlen_type` for Fortran length semantics and `xmallocarray`/`xmalloc` for allocation.

## Control flow
- Both helpers normalize negative lengths to zero by computing `l = len > 0 ? len : 0`.
- Each allocates a destination buffer with one extra terminator slot.
- They then copy elements in a simple loop and append a `'\0'` terminator in the destination representation.

## Dependencies
- Includes `libgfortran.h`.
- Depends on runtime allocation helpers from `memory.c`.

## Integration points
- Intended for compiler-generated or runtime library paths that must move between default character kind and UCS-4 style character data.
- The exported prototypes make these helpers part of the runtime ABI used from outside the translation unit.

## Risks
- `convert_char4_to_char1` performs a narrowing copy with no range check; high code points are truncated to one byte.
- Allocation ownership is transferred to the caller; leaks are easy if the consumer path is careless.
- Null-termination is C-convenient but separate from normal fixed-length Fortran semantics, so callers must still track lengths correctly.

## Test/build signals
- The file is straightforward and platform-neutral; no conditional compilation appears here.
- Good coverage would include zero and negative lengths, round-tripping ASCII, and explicit truncation behavior for non-ASCII 4-byte characters.
- The absence of inline validation suggests tests must catch misuse at higher layers.
