# Research: sources/linux/fs/ubifs/key.h

## Purpose
`key.h` defines UBIFS key encoding and inline helpers for constructing, reading, writing, comparing, and classifying keys. UBIFS currently uses a simple 64-bit key scheme but keeps `struct ubifs_info *c` parameters to preserve a future extension point for alternate key formats.

## Important APIs and Data Structures
- `union ubifs_key` is treated as two 32-bit words in memory (`u32`) or little-endian on-flash words (`j32`).
- Simple keys encode inode number in the first 32 bits, key type in the high bits of the second word, and either block number or name hash in the remaining bits.
- Hash helpers include `key_mask_hash()`, `key_r5_hash()`, and `key_test_hash()`.
- Initializers include `ino_key_init()`, `dent_key_init()`, `dent_key_init_hash()`, `xent_key_init()`, `data_key_init()`, `trun_key_init()`, `invalid_key_init()`, and flash-format variants for inode, dent, and xent keys.
- Range helpers include `lowest_ino_key()`, `highest_ino_key()`, `lowest_dent_key()`, `lowest_xent_key()`, and `highest_data_key()`.
- Accessors include `key_type()`, `key_type_flash()`, `key_inum()`, `key_inum_flash()`, `key_hash()`, `key_hash_flash()`, `key_block()`, and `key_block_flash()`.
- Format conversion/comparison helpers include `key_read()`, `key_write()`, `key_write_idx()`, `key_copy()`, `keys_cmp()`, `keys_eq()`, `is_hash_key()`, and `key_max_inode_size()`.

## Control flow
There is no runtime state machine; all helpers are inline transformations. Callers construct an in-memory key from inode/name/block information, write it into on-flash nodes when packing journal or index nodes, read it back during scan/replay/GC, and compare it to navigate or update the TNC.

Directory and xattr keys first hash the encrypted or plain fscrypt name, mask out reserved readdir hash values, and combine that hash with the dent/xent key type. Data keys combine inode number with a logical UBIFS block number. Inode range keys set the second word to the lowest or highest possible value to support bulk TNC removals.

## Dependencies
- Depends on UBIFS constants such as `UBIFS_S_KEY_HASH_MASK`, `UBIFS_S_KEY_BLOCK_MASK`, `UBIFS_S_KEY_BLOCK_BITS`, `UBIFS_S_KEY_HASH_BITS`, key type constants, `UBIFS_MAX_KEY_LEN`, and `UBIFS_BLOCK_SIZE`.
- Uses `struct fscrypt_name` accessors `fname_name()` and `fname_len()` for names that may not be NUL-terminated or may be encrypted.
- Uses endian conversion helpers to separate in-memory and on-flash formats.
- Relies on `c->key_hash` and `c->key_fmt` supplied by UBIFS mount/superblock setup.

## Integration points
- Journal packing writes keys into dent, xent, inode, data, and truncation-related nodes.
- TNC lookup, insertion, removal, range deletion, and GC node replacement all compare these keys.
- Scan/replay/GC convert flash keys back to memory format for validation and TNC queries.
- Directory iteration and collision handling depend on masked name hashes, especially because hash values 0, 1, and 2 are reserved.
- Maximum inode size reported by `key_max_inode_size()` constrains file-size support for the active key format.

## Risks
- Bit layout constants are central; changing one without updating all helpers and media readers would make existing images unreadable.
- Directory and xattr keys are hash-based, so callers must handle collisions and double-hash/cookie behavior outside this header.
- Flash-format helpers zero unused key bytes for non-index nodes; using the wrong writer can leave unstable media bytes.
- `trun_key_init()` is replay-only and not an on-media truncation key, so misuse in persistent structures would be wrong.
- The `struct ubifs_info *c` parameter is mostly unused today, which can hide future key-format assumptions in callers.

## Test/build signals
- Compile coverage should catch inline helper API drift across all UBIFS translation units.
- Unit-style or debug tests should verify key construction, endian conversion, comparisons, range bounds, reserved hash masking, and max inode size.
- Filesystem tests should cover directory hash collisions, encrypted names, xattrs, data block lookups at high block numbers, and TNC range deletions.
