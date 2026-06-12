# Research: sources/linux/lib/crypto/riscv/poly1305-riscv.pl

## Purpose

`poly1305-riscv.pl` is a CRYPTOGAMS perlasm generator for RISC-V Poly1305. It emits scalar assembly for 64-bit and 32-bit RISC-V, with support for CHERI capability variants and optional fast unaligned access.

## Important APIs and Data Structures

- Generated public symbols: `poly1305_init`, `poly1305_blocks`, and `poly1305_emit`.
- The context stores accumulator limbs, clamped key limbs, and precomputed scaled key terms.
- The 64-bit path uses three accumulator words and two key words plus `r1 + r1 >> 2`.
- The 32-bit path uses five accumulator words, four key words, and scaled key terms.
- The generator maps architectural register names and rewrites selected instructions for CHERI flavours.

## Control Flow

The script writes an assembly file selected by `flavour`. `poly1305_init` clears the accumulator and, if a key is supplied, loads and clamps `r`. `poly1305_blocks` rounds input length down to complete 16-byte blocks, saves callee-saved registers, loads accumulator/key state, accumulates each block with the pad bit, multiplies by `r`, performs modular reduction, and stores the accumulator. `poly1305_emit` final-reduces the accumulator, conditionally selects the canonical value, adds the nonce, and writes the 16-byte tag with aligned or byte stores.

## Dependencies

The generator depends on Perl and RISC-V assembler support for the target XLEN. Generated code relies on multiply instructions, optional `__riscv_misaligned_fast`, optional `__riscv_zicfilp` landing pads, and CHERI-specific load/store rewrites when selected.

## Integration Points

`riscv/poly1305.h` declares the generated symbols as the RISC-V Poly1305 backend. The common Poly1305 library supplies API buffering and calls these functions for init, blocks, and final emission.

## Risks

Misaligned load handling has separate code paths and can read extra aligned words for reconstruction. The generator emits different context layouts for 32-bit and 64-bit paths, so wrappers must match the built object. Final conditional reduction and nonce addition must stay constant-time with respect to secret data.

## Test and Build Signals

Build signals include successful generation and assembly for rv64, rv32, and configured CHERI variants. Runtime signals include RFC7539 Poly1305 vectors, generic-vs-generated comparisons across aligned and unaligned inputs, complete-block truncation behavior, and tag emission tests around modulus boundaries.
