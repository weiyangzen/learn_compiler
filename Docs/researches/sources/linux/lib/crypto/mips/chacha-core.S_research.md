# Research: sources/linux/lib/crypto/mips/chacha-core.S

## Purpose

`mips/chacha-core.S` provides MIPS assembly implementations of ChaCha encryption and HChaCha block generation for the architecture crypto library path.

## Important APIs and Data Structures

- Global symbol `chacha_crypt_arch` implements the same ABI declared in `mips/chacha.h`.
- Global symbol `hchacha_block_arch` implements HChaCha for XChaCha setup.
- Register aliases `X0`..`X15` map the ChaCha state words to MIPS registers.
- Macros such as `AXR`, `STORE_ALIGNED`, `STORE_UNALIGNED`, and jump-table helpers encode quarter rounds and output handling.

## Control Flow

The encryption routine loads the 16-word ChaCha state, branches through aligned or unaligned store paths, runs the configured number of rounds by applying column and diagonal quarter-round macros, adds original state words for the ChaCha feed-forward, XORs keystream with input, stores output, advances counters, and loops for remaining bytes. The HChaCha routine runs the permutation and stores the selected output words without feed-forward.

## Dependencies

The assembly depends on MIPS register conventions, `asm/asm.h`, `asm/regdef.h`, endian configuration for byte ordering, and the C prototypes in `mips/chacha.h`. It is selected only when `CONFIG_CRYPTO_LIB_CHACHA_ARCH` routes `chacha.c` to the MIPS header.

## Integration Points

`chacha.c` includes `mips/chacha.h`, which declares these assembly symbols as the arch backend. `chacha20poly1305.c` benefits indirectly through `chacha20_crypt()` and `hchacha_block()`.

## Risks

Assembly must preserve the C ABI and callee-saved registers while managing stack storage. Endianness macros must serialize little-endian ChaCha output correctly on both endian variants. Partial-block and unaligned-output jump tables are correctness-sensitive. Counter carry behavior must match the generic implementation.

## Test and Build Signals

Build signals include successful MIPS assembly and linkage of `chacha_crypt_arch`/`hchacha_block_arch`. Runtime signals include ChaCha and XChaCha known-answer tests matching generic output for aligned, unaligned, full-block, and partial-block buffers.
