# Research: sources/linux/lib/crypto/mips/poly1305-mips.pl

## Purpose

`mips/poly1305-mips.pl` is a Perl generator for optimized MIPS Poly1305 assembly derived from OpenSSL/Cryptogams code.

## Important APIs and Data Structures

- It emits global assembly symbols `poly1305_init`, `poly1305_blocks`, and `poly1305_emit` for one or more MIPS ABI/word-size variants.
- Generated code operates on Poly1305 block state, message blocks, the high-bit parameter, nonce, and digest buffers as declared by `mips/poly1305.h`.
- The script embeds register allocation, carry propagation, limb arithmetic, and reduction sequences for Poly1305 modulo `2^130 - 5`.

## Control Flow

At build time the Perl script prints assembly text. The generated runtime routines initialize clamped key/state, process blocks in a loop with multiply-accumulate and modular reduction, and emit the final tag by carrying/reducing the accumulator and adding the nonce.

## Dependencies

The generator depends on Perl during build generation, MIPS assembler syntax, OpenSSL/Cryptogams-style helper conventions embedded in the script, and kernel build rules that turn the generated assembly into objects. Runtime integration depends on the prototypes in `mips/poly1305.h`.

## Integration Points

The generated symbols replace or accelerate generic Poly1305 routines for MIPS crypto library builds. `chacha20poly1305.c` benefits through the normal Poly1305 API when the architecture implementation is selected.

## Risks

Generated assembly is difficult to audit from the Perl source alone. ABI differences, endianness, and 32-bit versus 64-bit MIPS paths can break correctness if generation conditions are wrong. Poly1305 key clamping and final reduction are security-critical.

## Test and Build Signals

Build signals include successful Perl generation, assembly, and linkage of the three Poly1305 symbols. Runtime signals include Poly1305 KUnit vectors and ChaCha20-Poly1305 vectors matching generic output across full and partial blocks.
