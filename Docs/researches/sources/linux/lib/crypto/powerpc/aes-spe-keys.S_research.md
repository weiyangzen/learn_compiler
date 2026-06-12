# Research: sources/linux/lib/crypto/powerpc/aes-spe-keys.S

## Purpose
`aes-spe-keys.S` expands AES keys and derives decryption round keys for the PowerPC SPE AES implementation.

## Important APIs/Data Structures
- `_GLOBAL(ppc_expand_key_128)`, `_GLOBAL(ppc_expand_key_192)`, and `_GLOBAL(ppc_expand_key_256)` produce encryption round keys.
- `_GLOBAL(ppc_generate_decrypt_key)` derives inverse round keys from encryption keys.
- `LOAD_KEY` handles endian-specific input loads.
- `LS_BOX` uses the encryption table S-box, and `GF8_MUL` implements finite-field multiply by two.

## Control Flow
Each expand routine loads the raw key words, stores the initial round key, then iterates AES key schedule rounds with rotation, S-box substitution, RCON update, and word XOR chaining. The decrypt-key generator swaps first/last round keys and applies inverse MixColumns to middle round keys.

## Dependencies
- Includes `asm/ppc_asm.h`.
- Reads `PPC_AES_4K_ENCTAB` from `aes-tab-4k.S` for S-box values.
- Called from `aes.h` SPE key preparation.

## Integration Points
The generated key format is consumed by `aes-spe-core.S` and `aes-spe-modes.S`. Symbols are exported by `aes.h` when `CONFIG_SPE` is enabled.

## Risks
Endian-specific load behavior must match the mode wrappers. The stack/register cleanup clears several temporary registers, and regressions could leak key material.

## Test/Build Signals
Build should resolve all exported key symbols. Tests should compare expanded-key encryption/decryption with AES-128, AES-192, and AES-256 known-answer vectors.
