# Research: sources/linux/lib/crypto/arm/sha256-armv4.pl

## Purpose

This Perl perlasm generator emits ARM SHA-224/SHA-256 compression assembly for scalar ARM, NEON, and an ARMv8 SHA2 instruction path. It is source code for generated assembly rather than a runtime Perl component.

## Important APIs/Data Structures

The generated symbols include `sha256_block_data_order`, `sha256_block_data_order_neon`, and `sha256_block_data_order_armv8`. The generator defines the `K256` constants table, scalar round helpers `BODY_00_15()` and `BODY_16_XX()`, NEON schedule helpers `Xupdate()` and `Xpreload()`, and a hardware SHA2 block body using `sha256h`, `sha256h2`, `sha256su0`, and `sha256su1`.

## Control Flow

At generation time the script chooses an assembler translator from the requested flavour, emits scalar code and constants, then emits optional NEON and SHA2-instruction routines. The generated runtime code loads the digest state, iterates over 64-byte blocks, expands the message schedule, applies 64 SHA-256 rounds, adds the working state back, and stores the digest.

## Dependencies

It depends on `arm-xlate.pl` from the local or perlasm tree, Perl, and ARM assembler support for the selected flavour. The emitted kernel code is consumed by the ARM crypto build.

## Integration Points

`sources/linux/lib/crypto/arm/sha256.h` declares the scalar and NEON symbols and dispatches among scalar, NEON, and the separate CE transform depending on CPU features.

## Risks

Generator changes can alter multiple emitted functions at once. Endian conversion, stack slots, and perlasm translator behaviour are high-risk because generated assembly is difficult to review after macro expansion.

## Test and Build Signals

Signals include successful perlasm generation, ARM assembly compilation, SHA-224/SHA-256 known-answer tests for scalar and NEON outputs, and comparison against the generic implementation over single-block, multi-block, and unaligned input cases.
