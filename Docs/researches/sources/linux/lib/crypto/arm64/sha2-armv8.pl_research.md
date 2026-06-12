# Research: sources/linux/lib/crypto/arm64/sha2-armv8.pl

## Purpose

This Perl perlasm generator emits arm64 SHA-256 and SHA-512 block transform assembly. For SHA-256 it can also emit NEON and hardware SHA2 instruction variants.

## Important APIs/Data Structures

The generated main symbol is selected from the output name as `sha256_block_data_order` or `sha512_block_data_order`. For SHA-256 it also emits `sha256_block_neon` and non-kernel helper `sha256_block_armv8`. The generator defines SHA-2 constants tables `.LK256` or `.LK512` and round helpers for scalar, hardware SHA256, and NEON schedule generation.

## Control Flow

At generation time, the script infers SHA-256 versus SHA-512 from the output file name, chooses word size, constants, and round counts, then emits scalar code. When generating SHA-256 it additionally emits hardware SHA2 and NEON bodies. Runtime code loads digest state, processes each block, updates the message schedule, applies SHA-2 rounds, and stores the chaining state.

## Dependencies

It depends on Perl, `arm-xlate.pl`, arm64 assembler support, and the kernel build’s generated assembly pipeline. Non-kernel branches reference OpenSSL capability plumbing but kernel builds use direct exported symbols.

## Integration Points

`sources/linux/lib/crypto/arm64/sha256.h` declares the generated SHA-256 scalar and NEON symbols. `sources/linux/lib/crypto/arm64/sha512.h` declares the generated SHA-512 scalar symbol.

## Risks

The output-name-driven mode selection is easy to break in build integration. Perlasm changes affect multiple generated functions and both SHA-256 and SHA-512. Endian handling and stack scratch layout are critical.

## Test and Build Signals

Signals include successful generation for SHA-256 and SHA-512 outputs, assembly success, SHA-224/256/384/512 vectors, and parity among scalar, NEON, CE, and generic paths where available.
