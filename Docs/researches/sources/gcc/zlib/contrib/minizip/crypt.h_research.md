# Research: sources/gcc/zlib/contrib/minizip/crypt.h

## Purpose
- This header embeds MiniZip's traditional PKWARE encryption and decryption primitives for password-protected ZIP entries.
- It is intentionally limited to the legacy stream cipher used by classic ZIP files and explicitly does not implement WinZip AES or PKZIP strong encryption.

## Important APIs/Data Structures
- The core helpers are `decrypt_byte`, `update_keys`, `init_keys`, and `crypthead`, with convenience macros `zdecode` and `zencode` layered on top.
- State is carried in the three-element key array `pkeys` plus a zlib CRC table pointer, matching the classic PKZIP algorithm structure.
- The compile-time macro `INCLUDECRYPTINGCODE_IFCRYPTALLOWED` gates generation of the randomized 12-byte encryption header via `crypthead`.

## Control Flow
- Key setup starts from fixed constants, folds each password byte through `update_keys`, and then uses `decrypt_byte` to produce the pseudo-random stream.
- When encryption support is enabled, `crypthead` seeds `rand()`, encrypts a random header, and appends the high CRC bytes needed by the traditional ZIP password check.

## Dependencies
- The code depends on zlib's CRC table type `z_crc_t` and on C runtime functions such as `rand`, `srand`, and `time`.
- It is pulled into higher-level zip or unzip logic only when the surrounding source deliberately leaves encryption enabled at compile time.

## Integration Points
- This header is intended to be included directly into `zip.c` or `unzip.c` so the compiler can inline the small helper routines into archive read/write code paths.
- Its macros are the bridge between password-handling code and raw byte processing: the higher-level code feeds bytes through `zencode`/`zdecode` while maintaining the key state.

## Risks
- Traditional PKWARE encryption is cryptographically weak and the comments openly frame it as legacy compatibility code rather than modern security.
- The implementation uses `rand()` plus time-based seeding for header bytes, which is predictable and unsuitable for any stronger security claim.

## Test/Build Signals
- The file itself documents feature limits very clearly, especially the lack of AES support and the need to define `NOCRYPT` or `NOUNCRYPT` when the code is unwanted.
- Testing is indirect: correctness shows up when encrypted ZIP entries can be created or decoded by higher-level MiniZip code built with these helpers enabled.
