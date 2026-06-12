# Research: sources/linux/lib/crypto/riscv/sha512-riscv64-zvknhb-zvkb.S

## Purpose

`sha512-riscv64-zvknhb-zvkb.S` implements SHA-512 block compression using RISC-V vector SHA-2 instructions. It is also used by SHA-384 because both share the SHA-512 compression function.

## Important APIs and Data Structures

- Exported symbol: `sha512_transform_zvknhb_zvkb(struct sha512_block_state *state, const u8 *data, size_t nblocks)`.
- LMUL=2 vector registers hold four 64-bit words per schedule/state group.
- `K512` stores the 80 SHA-512 round constants.
- Macros `sha512_4rounds` and `sha512_16rounds` wrap constant loading, `vsha2cl`, `vsha2ch`, and `vsha2ms`.

## Control Flow

The function prepares the merge mask and state shuffle indices, loads the state in the operand layout expected by the SHA instructions, and loops over 128-byte blocks. Each block reloads the constant pointer, saves previous state, loads and byte-swaps four message vectors, executes 80 rounds in five 16-round groups, adds the previous state, and repeats. The final state is shuffled back and stored.

## Dependencies

The file requires RV64I, RISC-V V with VLEN >= 128, `Zvknhb` for SHA-512 instructions, `Zvkb` for byte reversal, and caller-managed vector state.

## Integration Points

`riscv/sha512.h` declares this transform and calls it from `sha512_blocks()` when feature checks pass. The generic SHA-512/SHA-384 library handles buffering, padding, and digest truncation.

## Risks

LMUL=2 register allocation makes overlap errors costly. The state index constants must match 64-bit state layout and the vector SHA instruction operand order. Constants are reloaded per block through `K`, so relocation and rodata alignment must be valid.

## Test and Build Signals

Build signals include assembler acceptance of `+zvknhb,+zvkb` and LMUL=2 vector SHA instructions. Runtime signals include SHA-512 and SHA-384 known-answer tests, multi-block comparisons with generic code, and extension-gated fallback checks.
