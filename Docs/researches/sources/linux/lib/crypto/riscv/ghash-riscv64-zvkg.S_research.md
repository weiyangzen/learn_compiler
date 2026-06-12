# Research: sources/linux/lib/crypto/riscv/ghash-riscv64-zvkg.S

## Purpose

`ghash-riscv64-zvkg.S` implements GHASH block processing using the RISC-V vector `Zvkg` GCM/GMAC extension. It is a compact backend around the `vghsh.vv` instruction.

## Important APIs and Data Structures

- Exported symbol: `ghash_zvkg(u8 accumulator[GHASH_BLOCK_SIZE], const u8 key[GHASH_BLOCK_SIZE], const u8 *data, size_t nblocks)`.
- Arguments map to `a0` accumulator, `a1` key, `a2` data, and `a3` block count.
- Vector registers `v1`, `v2`, and `v3` hold accumulator, key, and current input block.
- `vsetivli zero, 4, e32, m1` configures a 128-bit block as four 32-bit lanes.

## Control Flow

The function loads the accumulator and key, then loops over `nblocks`. Each iteration loads one 16-byte data block, applies `vghsh.vv` to update the accumulator, advances the data pointer, decrements the block count, and repeats. It stores the final accumulator and returns.

## Dependencies

The file requires RV64I, RISC-V V with VLEN >= 128, `Zvkg`, Linux linkage macros, and a caller that has enabled vector state.

## Integration Points

`riscv/gf128hash.h` declares this backend, converts accumulator/key representations as needed, and gates calls on `have_zvkg` and SIMD usability.

## Risks

The function comment states `nblocks` must be nonzero; a zero call would underflow the loop counter after processing an unintended block. It assumes the accumulator and key are in GHASH byte format, not the library's POLYVAL format. Vector state management is entirely the caller's responsibility.

## Test and Build Signals

Build signals include assembler support for `vghsh.vv`. Runtime signals include GHASH known-answer tests, one-block and multi-block comparisons with generic GHASH, and explicit checks that wrappers avoid zero-block calls.
