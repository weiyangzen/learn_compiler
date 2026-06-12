# Research: sources/linux/lib/crypto/powerpc/aes-spe-modes.S

## Purpose
`aes-spe-modes.S` provides PowerPC SPE AES wrappers for single-block AES and ECB, CBC, CTR, and XTS modes.

## Important APIs/Data Structures
- `_GLOBAL(ppc_encrypt_aes)` and `_GLOBAL(ppc_decrypt_aes)` process one block.
- `_GLOBAL(ppc_encrypt_ecb)`, `_GLOBAL(ppc_decrypt_ecb)`, `_GLOBAL(ppc_encrypt_cbc)`, `_GLOBAL(ppc_decrypt_cbc)`, `_GLOBAL(ppc_crypt_ctr)`, `_GLOBAL(ppc_encrypt_xts)`, and `_GLOBAL(ppc_decrypt_xts)` process modes.
- `INITIALIZE_CRYPT()` and `FINALIZE_CRYPT()` manage stack, LR, nonvolatile GPR/SPE registers, and table pointers.
- `GF128_MUL()` updates XTS tweaks.

## Control Flow
Each wrapper loads input/IV with endian-specific macros, sets the first round key with `START_KEY`, calls `ppc_encrypt_block` or `ppc_decrypt_block`, applies final xor, and stores output. ECB loops forward over full blocks. CBC encryption chains forward; CBC decryption processes from the end to support overlap. CTR handles full blocks and a bytewise partial tail. XTS optionally encrypts the initial tweak and updates it after each block.

## Dependencies
- Includes `asm/ppc_asm.h` and `aes-spe-regs.h`.
- Calls block routines from `aes-spe-core.S` and uses tables from `aes-tab-4k.S`.

## Integration Points
Symbols are exported by `aes.h` under `CONFIG_SPE` and used by PowerPC AES glue.

## Risks
Length units differ by mode comments and ABI expectations; CTR accepts partial bytes while ECB/CBC operate on full blocks. Overlap handling relies on CBC decrypt reverse traversal.

## Test/Build Signals
Tests should include AES mode known-answer vectors, in-place CBC decrypt, CTR partial tails, XTS tweak progression, and both endian configurations where available.
