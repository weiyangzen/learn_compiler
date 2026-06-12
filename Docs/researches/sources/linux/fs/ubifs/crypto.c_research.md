# Research: sources/linux/fs/ubifs/crypto.c

## Purpose

`crypto.c` adapts UBIFS to the generic fscrypt layer. It stores and retrieves encryption contexts as UBIFS xattrs, supplies fscrypt operations for inode setup, and encrypts/decrypts UBIFS data-node payloads in place while preserving the original compressed length.

## Important APIs/Data Structures

- `ubifs_crypt_operations`: exported `struct fscrypt_operations` used by UBIFS superblock/inode setup.
- Context callbacks:
  - `ubifs_crypt_get_context()`.
  - `ubifs_crypt_set_context()`.
  - `ubifs_crypt_empty_dir()`.
- Data-node APIs:
  - `ubifs_encrypt()`.
  - `ubifs_decrypt()`.
- Important fields:
  - `struct ubifs_data_node::data`: encrypted/decrypted payload area.
  - `struct ubifs_data_node::compr_size`: stores the pre-padding compressed length for encrypted nodes.
  - `struct ubifs_inode::i_crypt_info`: offset is advertised through `inode_info_offs`.

## Control Flow

`ubifs_crypt_get_context()` reads `UBIFS_XATTR_NAME_ENCRYPTION_CONTEXT` through UBIFS xattr lookup. `ubifs_crypt_set_context()` writes the same xattr without requiring the inode lock because it is used while a new inode is not visible. `ubifs_crypt_empty_dir()` delegates emptiness checks to `ubifs_check_dir_empty()`.

`ubifs_encrypt()` receives a data node whose payload is already compressed or otherwise prepared. It rounds `in_len` up to `UBIFS_CIPHER_BLOCK_SIZE`, records the original `in_len` in `dn->compr_size`, zero-fills padding bytes, and calls `fscrypt_encrypt_block_inplace()` using the logical UBIFS block number. On success, it returns the padded encrypted length through `out_len`.

`ubifs_decrypt()` validates `dn->compr_size` against `UBIFS_BLOCK_SIZE` and the encrypted data length provided by the caller. It decrypts the whole encrypted extent with `fscrypt_decrypt_block_inplace()`, then returns the original compressed length through `out_len`.

## Dependencies

- Depends on UBIFS xattr APIs: `ubifs_xattr_get()` and `ubifs_xattr_set()`.
- Depends on directory logic via `ubifs_check_dir_empty()`.
- Depends on fscrypt block helpers and symlink/inode setup indirectly through `ubifs_crypt_operations`.
- Uses page helpers `virt_to_page()` and `offset_in_page()`.
- Uses UBIFS constants `UBIFS_CIPHER_BLOCK_SIZE`, `UBIFS_BLOCK_SIZE`, and `UBIFS_XATTR_NAME_ENCRYPTION_CONTEXT`.

## Integration Points

- `dir.c` prepares new encrypted inodes with fscrypt and calls fscrypt filename/link helpers for encrypted directories.
- `file.c` calls `ubifs_decrypt()` before decompression when reading data nodes and the journal write path calls `ubifs_encrypt()` after compression before storage.
- `ubifs_crypt_operations` connects UBIFS inode private data layout, context xattrs, empty-directory checks, and legacy key prefix to fscrypt.
- Directory removal and rename correctness depends on `empty_dir` being consistent with UBIFS TNC directory entries.

## Risks

- `dn->compr_size` is trusted after validation. Corruption or wrong endian handling would make decompression consume the wrong length.
- `ubifs_encrypt()` assumes `*out_len` is large enough for the padded length and asserts this through `ubifs_assert()`.
- The encrypted payload is padded with zeroes before encryption; callers must not treat padded bytes as meaningful compressed data after decrypt.
- Context creation is intentionally unlocked for new inodes. Calling it for visible inodes would violate the assumption in the comment.
- Wrong block numbers would break fscrypt IV derivation and make data undecryptable.

## Test/Build Signals

- Requires fscrypt-enabled kernel configuration and UBIFS encryption support paths.
- Tests should create encrypted regular files, symlinks, and directories, then verify lookup, read, write, rename, and rmdir behavior.
- Data-node tests should cover compressed lengths that are already cipher-block aligned and those that require padding.
- Corruption tests can modify `compr_size` to validate `-EINVAL` handling and error messages.
