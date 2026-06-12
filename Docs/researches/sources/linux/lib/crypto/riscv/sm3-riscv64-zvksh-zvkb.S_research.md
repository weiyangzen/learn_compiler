# Research: sources/linux/lib/crypto/riscv/sm3-riscv64-zvksh-zvkb.S

## Purpose

`sm3-riscv64-zvksh-zvkb.S` implements SM3 block compression using RISC-V vector SM3 and bit-manipulation crypto extensions. It accelerates complete 512-bit SM3 blocks.

## Important APIs and Data Structures

- Exported symbol: `sm3_transform_zvksh_zvkb(struct sm3_block_state *state, const u8 *data, size_t nblocks)`.
- LMUL=2 vector registers hold the eight-word state, previous state, message vectors, and temporaries.
- Macro `sm3_8rounds` performs eight rounds with `vsm3c.vi` and advances the message schedule with `vsm3me.vv`.
- `vrev8.v` handles endian conversion for state storage.

## Control Flow

The function loads and byte-swaps the current state. For each block, it saves the previous state, loads two 256-bit halves of the message block, performs eight groups of eight SM3 rounds while alternating the message vectors, XORs in the previous state as SM3 requires, and repeats for remaining blocks. It byte-swaps the final state and stores it.

## Dependencies

The file requires RV64I, RISC-V V with VLEN >= 128, `Zvksh` for SM3 instructions, `Zvkb` for byte reversal, and caller-managed vector state.

## Integration Points

`riscv/sm3.h` declares this transform and dispatches to it from `sm3_blocks()` when the static key is enabled and SIMD use is allowed.

## Risks

The SM3 round immediate values and message-vector swapping must align exactly with the algorithm schedule. State endian conversion differs from SHA-2 vector files because SM3's state update uses XOR. The function assumes `nblocks` describes complete blocks and that vector state is already enabled.

## Test and Build Signals

Build signals include assembler support for `+zvksh,+zvkb`. Runtime signals include SM3 known-answer tests, multi-block generic-vs-vector comparisons, and extension-gated fallback coverage.
