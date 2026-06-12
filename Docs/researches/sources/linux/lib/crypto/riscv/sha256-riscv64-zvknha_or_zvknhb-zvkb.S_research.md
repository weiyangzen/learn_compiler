# Research: sources/linux/lib/crypto/riscv/sha256-riscv64-zvknha_or_zvknhb-zvkb.S

## Purpose

`sha256-riscv64-zvknha_or_zvknhb-zvkb.S` implements SHA-256 block compression using RISC-V vector SHA-2 instructions plus vector bit-manipulation. It accelerates complete 512-bit blocks.

## Important APIs and Data Structures

- Exported symbol: `sha256_transform_zvknha_or_zvknhb_zvkb(struct sha256_block_state *state, const u8 *data, size_t nblocks)`.
- Vector registers hold four-word groups of the message schedule, state halves `{f,e,b,a}` and `{h,g,d,c}`, constants, masks, and previous state.
- `K256` stores the 64 SHA-256 round constants as 32-bit words.
- Macros `sha256_4rounds` and `sha256_16rounds` wrap `vsha2cl`, `vsha2ch`, and `vsha2ms`.

## Control Flow

The function loads constants into vector registers, prepares an index vector for state shuffling, and loads the current hash state. For each block, it saves the previous state, loads and byte-swaps four groups of message words, executes 64 rounds in four 16-round groups while expanding the message schedule, adds the previous state, and loops. The final shuffled state is stored back to memory.

## Dependencies

The file requires RV64I, RISC-V V with VLEN >= 128, either `Zvknha` or `Zvknhb` for SHA-256 instructions, and `Zvkb` for byte reversal. It assumes vector state is enabled by the caller.

## Integration Points

`riscv/sha256.h` declares and calls this function under `kernel_vector_begin()` when extension checks pass. Generic SHA-256 handles fallback, buffering, and finalization.

## Risks

The state shuffle indices are subtle and must match the vector SHA instruction operand layout. The file sets `.option arch, +zvknha, +zvkb` even though the wrapper permits `Zvknhb` as an alternative provider of SHA-256 instructions; assembler/toolchain support must align with that convention. Zero-block calls should be avoided by wrappers.

## Test and Build Signals

Build signals include assembler support for the vector SHA and bitmanip instructions. Runtime signals include SHA-256 known-answer tests, multi-block tests, generic-vs-vector comparisons, and coverage on systems reporting either `Zvknha` or `Zvknhb`.
