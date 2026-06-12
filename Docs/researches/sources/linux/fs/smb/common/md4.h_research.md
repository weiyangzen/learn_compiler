# Research: sources/linux/fs/smb/common/md4.h

## Purpose
This header declares the shared MD4 context layout and digest API used by SMB/CIFS code. It provides constants for digest, block, and hash sizes plus prototypes for init/update/final operations.

## Important APIs/Data Structures
- `MD4_DIGEST_SIZE`, `MD4_HMAC_BLOCK_SIZE`, `MD4_BLOCK_WORDS`, `MD4_HASH_WORDS`: size constants for callers and the implementation.
- `struct md4_ctx`: holds four hash words, one 64-byte block as sixteen `u32` words, and a byte counter.
- `cifs_md4_init(struct md4_ctx *mctx)`, `cifs_md4_update(struct md4_ctx *mctx, const u8 *data, unsigned int len)`, `cifs_md4_final(struct md4_ctx *mctx, u8 *out)`: streaming digest interface.

## Control Flow
The header has no runtime control flow. Its include guard protects declarations, includes `<linux/types.h>`, and exposes the context plus functions implemented by `cifs_md4.c`.

## Dependencies
It depends on kernel fixed-width integer typedefs such as `u8`, `u32`, and `u64`.

## Integration Points
Consumers include this header to allocate `struct md4_ctx` and call the exported MD4 helpers. The implementation exports the functions with GPL-only symbols.

## Risks
- The context layout is part of the in-kernel API for direct stack or heap allocation; changing it requires all users to be rebuilt and may affect assumptions in the implementation.
- MD4 is cryptographically obsolete, so usage should remain limited to SMB/CIFS compatibility paths that require it.

## Test/Build Signals
Compile-time signals include successful inclusion from `cifs_md4.c` and any SMB authentication code using the API. Runtime confidence should come from known RFC1320 MD4 vectors and SMB authentication compatibility tests.
