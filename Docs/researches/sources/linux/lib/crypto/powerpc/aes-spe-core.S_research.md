# Research: sources/linux/lib/crypto/powerpc/aes-spe-core.S

## Purpose
`aes-spe-core.S` implements the inner AES encrypt and decrypt round functions for PowerPC SPE, operating on one 16-byte block already loaded into registers.

## Important APIs/Data Structures
- `_GLOBAL(ppc_encrypt_block)` performs AES round transformation using encryption tables.
- `_GLOBAL(ppc_decrypt_block)` performs AES inverse round transformation using decryption tables.
- Uses register aliases from `aes-spe-regs.h`.
- Uses table lookup macros `LAH`, `LAL`, `LAE`, `LAD`, `LBE`, and `LBD`.

## Control Flow
Callers pre-xor the input block with the first round key and set the table pointer, key pointer, and CTR loop count. Each routine runs paired table-driven rounds in a loop, advances the key pointer, then performs the final S-box-style round and returns output words in data/working registers for the caller's final key xor.

## Dependencies
- Includes `asm/ppc_asm.h` and `aes-spe-regs.h`.
- Depends on AES tables from `aes-tab-4k.S` and on mode wrappers in `aes-spe-modes.S` to save registers and set up ABI state.

## Integration Points
Called by all SPE AES single-block and mode functions. It is not a standalone C ABI wrapper because it does no stack handling.

## Risks
The table lookups can expose cache-timing behavior. Register and CTR setup is an implicit contract with callers, so changes in wrappers can silently break encryption.

## Test/Build Signals
PowerPC SPE assembly builds are the first signal. Runtime tests should verify AES encrypt/decrypt known-answer vectors through ECB, CBC, CTR, and XTS wrappers.
