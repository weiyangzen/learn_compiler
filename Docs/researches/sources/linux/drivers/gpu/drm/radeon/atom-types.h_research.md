# Research: sources/linux/drivers/gpu/drm/radeon/atom-types.h

## Purpose
This header maps ATOM BIOS type aliases to kernel integer types and defines the ATOM endianness flag used by parser code.

## Important APIs/data structures
- `USHORT` maps to `uint16_t`.
- `ULONG` maps to `uint32_t`.
- `UCHAR` maps to `uint8_t`.
- `ATOM_BIG_ENDIAN` defaults to `1` when `__BIG_ENDIAN` is defined and `0` otherwise, unless already defined.

## Control flow
Compile-time conditionals set `ATOM_BIG_ENDIAN` based on architecture endianness only if no previous definition exists.

## Dependencies
The header depends on fixed-width integer typedefs already being available to the including code. It also depends on the compiler or kernel headers defining `__BIG_ENDIAN` on big-endian targets.

## Integration points
ATOM BIOS parser headers and source files use these aliases to mirror firmware naming while retaining kernel fixed-width types. The endianness macro can guide parser behavior in ATOM code.

## Risks
The header does not include `<linux/types.h>` itself, so it relies on include order for `uint16_t`, `uint32_t`, and `uint8_t`. Type alias sizes are firmware ABI sensitive and must not change.

## Test/build signals
Compile tests on little-endian and big-endian targets should verify `ATOM_BIG_ENDIAN` defaults correctly and the fixed-width aliases are available through include order.
