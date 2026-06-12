# Research: sources/linux/lib/crypto/powerpc/aes-tab-4k.S

## Purpose
`aes-tab-4k.S` defines the PowerPC SPE AES lookup tables used by encryption, decryption, and key expansion.

## Important APIs/Data Structures
- `PPC_AES_4K_ENCTAB` is the encryption T-table plus S-box-access layout.
- `PPC_AES_4K_DECTAB` is the decryption T-table.
- `PPC_AES_4K_DECTAB2` is the inverse S-box byte table.
- The `R(a, b, c, d)` macro emits rotated 32-bit table words.

## Control Flow
There is no executable control flow. The file emits aligned `.data` tables, with encryption data first, then decryption tables and inverse S-box data.

## Dependencies
- Consumed by `aes-spe-core.S`, `aes-spe-keys.S`, and `aes-spe-modes.S`.
- Table layout assumes the SPE load instructions and address-building patterns used by the core macros.

## Integration Points
These global symbols are linked into the PowerPC AES implementation and provide the lookup data for all SPE AES rounds and key schedule S-box operations.

## Risks
The comments note cache-timing exposure from table lookups. Alignment and exact table offsets are part of the assembly ABI; moving data or changing rotation order can break encryption.

## Test/Build Signals
Build should resolve `PPC_AES_4K_ENCTAB`, `PPC_AES_4K_DECTAB`, and `PPC_AES_4K_DECTAB2`. AES known-answer vectors through every mode validate table contents and offsets.
