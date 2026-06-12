# Research: sources/gcc/libiberty/crc32.c

## Purpose
`crc32.c` implements `xcrc32`, a table-driven 32-bit CRC routine used by `libiberty`. The comment explicitly notes the `gdb` remote protocol `qCRC` use case and documents the exact polynomial and non-reflected algorithm variant.

## Important APIs/Data Structures
- Public API: `unsigned int xcrc32 (const unsigned char *buf, int len, unsigned int init)`.
- Static data: `crc32_table[256]`, a precomputed table for the polynomial `0x04c11db7`.
- Embedded documentation describes the CRC parameterization:
  - width 32
  - poly `0x04c11db7`
  - caller-supplied init, usually `0xffffffff`
  - `RefIn=false`, `RefOut=false`, `XorOut=0`.

## Control Flow
- The function initializes `crc` from the caller-provided `init`.
- It iterates byte-by-byte over `buf` while decrementing `len`.
- For each byte, it computes the table index from the current high CRC byte XOR the next input byte, then updates `crc` as `(crc << 8) ^ crc32_table[index]`.
- It returns the final CRC directly, which lets callers chain multi-buffer computations by feeding the previous return value back as `init`.

## Dependencies
- Includes `config.h` when available and `libiberty.h`.
- Has no dynamic allocation, no external helper calls, and no platform-specific branches in the active implementation.
- The only algorithm dependency is the fixed static lookup table embedded in the file.

## Integration Points
- The file comment ties the function to `gdb` remote protocol compatibility, making interoperability a more important constraint than matching the most common reflected CRC-32 variant.
- As a `libiberty` utility routine, it is expected to be compiled into the library and used by consumers needing this exact CRC flavor.
- `configure.ac` provides the broader build integration, but this file itself has no conditional feature logic beyond optional `config.h` inclusion.

## Risks
- The implementation intentionally does not match the common reflected CRC-32 form. Replacing it with a “standard” CRC routine would silently break protocol compatibility.
- `len` is a signed `int`; negative inputs are not validated and would skip the loop entirely, leaving `init` unchanged.
- The correctness of the function depends entirely on the table matching the documented polynomial and bit ordering. Any table regeneration error would corrupt all results.

## Test/Build Signals
- Good validation signals are:
  - identical results across single-buffer and multi-buffer incremental runs,
  - agreement with the documented `gdb`-style initialization value `0xffffffff`,
  - stable outputs for known byte sequences.
- Build-wise this is a low-risk file: success mostly means the table compiles and `xcrc32` links into the library.
- The absence of runtime allocation or host-specific logic makes deterministic regression tests straightforward and high value.
