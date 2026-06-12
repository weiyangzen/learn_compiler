# Research: sources/linux/include/linux/zutil.h

## Purpose

This header provides internal zlib utility definitions for the kernel compression library. It is explicitly not an application interface; it supplies shared constants, typedefs, block-type values, dictionary flags, checksum callback typing, and an inline Adler-32 implementation.

## Important APIs/Data Structures

- Typedefs: `uch`, `ush`, and `ulg` as compact aliases for unsigned character, short, and long types.
- Deflate block constants: `STORED_BLOCK`, `STATIC_TREES`, and `DYN_TREES`.
- Match constants: `MIN_MATCH` and `MAX_MATCH`.
- Header flag: `PRESET_DICT`, the preset dictionary flag in a zlib header.
- Platform default: `OS_CODE`, defaulting to Unix value `0x03` when not overridden.
- Callback type: `check_func`, taking a current checksum, byte buffer, and length.
- Adler-32 constants/macros: `BASE`, `NMAX`, and unrolled update helpers `DO1`, `DO2`, `DO4`, `DO8`, `DO16`.
- Inline function: `zlib_adler32(uLong adler, const Byte *buf, uInt len)`.

## Control Flow

`zlib_adler32()` splits the incoming checksum into low and high 16-bit accumulators. If `buf` is `NULL`, it returns the initial Adler-32 value `1L`. Otherwise it processes input in chunks of at most `NMAX`, which keeps accumulator arithmetic within 32-bit-safe limits before taking modulo `BASE`. Inside each chunk, it updates sixteen bytes at a time through the `DO16` macro, then handles the remaining tail byte-by-byte. At the end of each chunk, both accumulators are reduced modulo `BASE`; the final checksum packs `s2` into the high half and `s1` into the low half.

## Dependencies

The header includes `linux/zlib.h` for zlib public types such as `uLong`, `Byte`, and `uInt`; `linux/string.h`; and `linux/kernel.h`. Its checksum function is inline, so every including translation unit receives the implementation.

## Integration Points

Deflate/inflate implementation files use this header for shared constants and the Adler-32 helper. The `check_func` type lets code abstract over checksum routines while keeping a common signature. `OS_CODE` can be overridden by the build or architecture before inclusion.

## Risks

- The file is internal and marked subject to change; external consumers should use `linux/zlib.h` instead.
- The checksum macros assume local variables named `s1`, `s2`, and `buf`, so they are not general-purpose helpers.
- `zlib_adler32()` returns the initial checksum when `buf == NULL` regardless of `len`, matching zlib convention but easy to misuse.
- Chunking by `NMAX` is part of overflow control; modifying it without rechecking the arithmetic bound can break correctness.

## Test/Build Signals

Useful tests compare `zlib_adler32(0L, NULL, 0)` and incremental checksum updates against known Adler-32 vectors. Build signals include successful inclusion by zlib implementation units and absence of duplicate symbol issues, since the checksum implementation is `static inline`.
