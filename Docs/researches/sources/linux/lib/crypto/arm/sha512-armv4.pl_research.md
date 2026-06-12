# Research: sources/linux/lib/crypto/arm/sha512-armv4.pl

## Purpose

This Perl perlasm generator emits ARM SHA-384/SHA-512 compression assembly, including a scalar ARM implementation and a NEON implementation optimized for 64-bit SHA-512 arithmetic on 32-bit ARM.

## Important APIs/Data Structures

The generated symbols are `sha512_block_data_order` and `sha512_block_data_order_neon`. It emits the `K512` 80-entry constants table and uses generator helpers `BODY_00_15()`, `NEON_00_15()`, and `NEON_16_79()` to build the scalar and NEON round bodies. The runtime state is the eight 64-bit SHA-512 chaining words in `struct sha512_block_state`.

## Control Flow

The script selects a perlasm translator and writes assembly. Generated scalar code loads state and input, expands the message schedule, runs 80 SHA-512 rounds, and stores the updated state. Generated NEON code uses vector registers for schedule and working variables while processing each 128-byte block.

## Dependencies

It depends on Perl, `arm-xlate.pl`, assembler support for the requested ARM flavour, and kernel integration that builds the generated assembly. It is paired with the ARM SHA-512 header.

## Integration Points

`sources/linux/lib/crypto/arm/sha512.h` declares the generated scalar and NEON symbols and selects the NEON function when `cpu_has_neon()` and SIMD usability allow it.

## Risks

Generated assembly is sensitive to translator differences, endian handling, stack layout, and callee-saved register discipline. SHA-512’s 64-bit arithmetic on ARM32 makes carry propagation especially risky.

## Test and Build Signals

Signals include successful perlasm generation, assembly on ARM toolchains, SHA-384/SHA-512 known-answer tests for both scalar and NEON paths, and parity with the generic implementation over long multi-block messages.
