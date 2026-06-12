# Research: sources/linux/drivers/gpu/drm/radeon/atom-bits.h

## Purpose
This header provides small little-endian BIOS byte/word/dword access helpers and convenience macros for ATOM BIOS parser contexts.

## Important APIs/data structures
- `get_u8(void *bios, int ptr)` reads one byte.
- `get_u16(void *bios, int ptr)` composes a 16-bit value from two bytes.
- `get_u32(void *bios, int ptr)` composes a 32-bit value from two 16-bit reads.
- `U8`, `U16`, and `U32` access `ctx->ctx->bios`.
- `CU8`, `CU16`, `CU32`, and `CSTR` access `ctx->bios`.

## Control flow
The helpers perform direct indexed reads from a BIOS byte array. The macros choose between nested and current parser context layouts at compile time.

## Dependencies
The header depends on fixed-width integer types and on callers defining a local variable named `ctx` with either `ctx->ctx->bios` or `ctx->bios` members matching the macro family used.

## Integration points
ATOM interpreter and parser code include this header to decode data tables and command streams without repeating byte-order logic.

## Risks
The helpers do not bounds-check BIOS offsets, so callers must validate table sizes. The macros are context-name dependent and can be fragile if used outside the expected parser functions. The code assumes little-endian layout of ATOM BIOS data regardless of CPU endianness.

## Test/build signals
Build failures will catch missing `ctx` shape in macro users. Runtime parser tests should include truncated BIOS tables and known ATOM data values to confirm offset and endian behavior.
