# Research: sources/linux/drivers/gpu/drm/amd/include/atom-bits.h

## Purpose

`atom-bits.h` provides small little-endian byte-reading helpers for AMD AtomBIOS parser code. It centralizes the common operations for reading 8-bit, 16-bit, and 32-bit values from a BIOS image buffer and exposes context-specific convenience macros.

The file is part of the AtomBIOS interpreter support layer. Its main purpose is to keep BIOS table parsing code concise while preserving the AtomBIOS byte order.

## Important APIs/Data Structures

The important APIs are three static inline functions:

`get_u8(void *bios, int ptr)` returns the byte at `ptr`.

`get_u16(void *bios, int ptr)` reads two bytes in little-endian order by combining `get_u8(bios, ptr)` and `get_u8(bios, ptr + 1)`.

`get_u32(void *bios, int ptr)` reads four bytes in little-endian order by combining two `get_u16` calls.

The macros `U8`, `U16`, and `U32` read through `ctx->ctx->bios`, which matches an interpreter/runtime context that contains a nested Atom context. The macros `CU8`, `CU16`, `CU32`, and `CSTR` read through `ctx->bios`, which matches code already holding the Atom context directly. `CSTR(ptr)` returns a character pointer into the BIOS buffer.

## Control Flow

The inline helpers are straight-line reads. `get_u16` delegates to `get_u8`, and `get_u32` delegates to `get_u16`; there are no branches or error paths.

Macro control flow is implicit through the caller's `ctx` variable. Parsing code expands `U16(offset)` or `CU32(offset)` at compile time, and the helper functions then index into the BIOS image at runtime.

## Dependencies

The header depends on fixed-width integer typedefs such as `uint8_t`, `uint16_t`, and `uint32_t` being visible before inclusion. It also assumes the including scope has a `ctx` variable with one of the expected layouts for the selected macro family.

It does not include bounds checking, endian-conversion headers, or AtomBIOS structure definitions. The helpers manually construct little-endian values and are independent of host CPU endianness for these reads.

## Integration Points

The header integrates with `atom.h` and AtomBIOS parser/interpreter implementation files that walk BIOS command/data tables. Call sites use `U*` macros while executing bytecode with an interpreter context and `CU*` macros while parsing with a direct Atom context.

`CSTR` is an integration point for BIOS strings: it returns a pointer into the firmware image rather than copying or validating the string.

## Risks

The largest risk is unchecked memory access. None of the helpers validate that `ptr`, `ptr + 1`, or `ptr + 3` are inside the BIOS image, so callers must validate table offsets and lengths before reading.

The macros are context-sensitive and require a correctly named `ctx` variable. Using `U16` in a direct-context function or `CU16` in an interpreter-context function will compile only if the accidental structure path exists, but it would read from the wrong object.

`CSTR` returns a raw pointer with no guarantee of NUL termination inside the BIOS bounds. Consumers must avoid unbounded string operations on malformed firmware data.

## Test/Build Signals

Build signals include successful inclusion in AtomBIOS parser code with the expected `ctx` layout and visible fixed-width integer types. Misuse usually appears as compile errors around `ctx->ctx->bios` or `ctx->bios`.

Runtime validation signals include successful AtomBIOS table parsing on little-endian and big-endian hosts, correct decoding of known BIOS offsets, and defensive callers preventing out-of-bounds reads when firmware tables are malformed.
