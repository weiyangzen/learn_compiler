# Research: sources/linux/fs/ceph/crypto.c

## Purpose

`crypto.c` implements CephFS fscrypt support. It connects Ceph inode metadata to Linux fscrypt operations, prepares encryption context for new inodes, encodes and decodes encrypted filenames, handles special encrypted snapshot names, prepares encrypted readdir, and encrypts/decrypts page data or sparse extents using Ceph's fixed crypto block size.

## Important APIs and Data Structures

- `ceph_fscrypt_ops` supplies fscrypt callbacks for context get/set, dummy policy lookup, empty-dir checks, inode info offset, and bounce-page requirement.
- `struct ceph_fscrypt_auth` stores Ceph's fscrypt auth wrapper: version, blob length, and fscrypt context blob.
- `struct ceph_fname` carries a directory inode, base64 name, optional binary ciphertext, lengths, and copy behavior for name conversion.
- Public helpers include `ceph_fscrypt_set_ops()`, `ceph_fscrypt_free_dummy_policy()`, `ceph_fscrypt_prepare_context()`, `ceph_fscrypt_as_ctx_to_req()`, `ceph_encode_encrypted_dname()`, `ceph_fname_to_usr()`, `ceph_fscrypt_prepare_readdir()`, and page/block encrypt/decrypt helpers.

## Control Flow

- `ceph_crypt_get_context()` validates `ci->fscrypt_auth`, version, and requested buffer length, then copies the embedded fscrypt context blob.
- `ceph_crypt_set_context()` builds a `ceph_fscrypt_auth`, sends it through `__ceph_setattr()`, and marks the inode encrypted on success.
- `ceph_fscrypt_prepare_context()` calls `fscrypt_prepare_new_inode()`. For encrypted children it allocates auth storage, fills a new fscrypt context, copies it into `ci->fscrypt_auth`, records its length, and sets `S_ENCRYPTED`.
- `ceph_fscrypt_as_ctx_to_req()` moves prepared fscrypt auth from ACL/security context into the MDS request.
- Snapshot names beginning with `_` are handled by `parse_longname()`, which parses `_<snapshot-name>_<inode-number>`, finds/loads the real snapshot inode, and adjusts the name length.
- `ceph_encode_encrypted_dname()` encrypts a cleartext name when the directory has a key, hashes ciphertext beyond `CEPH_NOHASH_NAME_MAX`, base64-encodes it with IMAP alphabet, and appends the snapshot inode suffix for special snapshot names.
- `ceph_fname_to_usr()` reverses presentation: handles special snapshot longnames, prepares readdir for encrypted dirs, returns raw names when no key is present, base64-decodes or uses supplied ciphertext when the key is present, calls `fscrypt_fname_disk_to_usr()`, and rebuilds special snapshot names.
- `ceph_fscrypt_prepare_readdir()` calls `__fscrypt_prepare_readdir()` and clears Ceph directory completeness if a previously locked encrypted dir becomes unlocked.
- Page helpers wrap fscrypt block encrypt/decrypt operations and iterate over Ceph fscrypt blocks. Sparse extent decryption validates block alignment, skips holes, and returns the end offset of decrypted data.

## Dependencies

- Depends on Linux fscrypt APIs, base64 helpers, SHA-256 hashing, xattr/setattr plumbing, and Ceph striper layout helpers.
- Uses Ceph inode fields `fscrypt_auth`, `fscrypt_auth_len`, `i_crypt_info`, `i_rsubdirs`, `i_rfiles`, and layout mapping for sparse extents.
- Interacts with MDS requests and ACL/security context via `ceph_acl_sec_ctx` and `ceph_mds_request`.

## Integration Points

- Superblock setup calls `ceph_fscrypt_set_ops()` to install fscrypt operations.
- Inode creation paths call `ceph_fscrypt_prepare_context()` and then move the context into MDS requests with `ceph_fscrypt_as_ctx_to_req()`.
- Directory and dentry code call encrypted-name encode/decode helpers for create/lookup/readdir/release paths.
- `addr.c` read/writeback paths call page encrypt/decrypt helpers and sparse extent decrypt helpers for encrypted file I/O.
- `caps.c` carries fscrypt auth and real encrypted file size in cap messages.

## Risks

- Filename length handling is subtle: encrypted names are base64 encoded, long ciphertext tails are hashed, and snapshot longnames must still fit Ceph name limits.
- Missing encryption keys intentionally expose raw encoded names; callers must respect `is_nokey`.
- Partial crypto blocks are ignored or rounded by block helpers; callers must align encrypted reads/writes correctly.
- `parse_longname()` may instantiate inodes when mounting below root; error and reference handling must remain balanced.
- `ceph_fscrypt_prepare_context()` allocates auth data before context generation; failures after allocation require callers to clean request/security context state.

## Test/Build Signals

- Build with `CONFIG_FS_ENCRYPTION=y`; the paired header provides stubs otherwise.
- Runtime tests should include encrypted file create, setattr context persistence, encrypted lookup/create, readdir before and after key load, nokey name presentation, long encrypted names requiring hashing, encrypted snapshot names with `_..._<ino>` format, encrypted buffered reads/writes, sparse reads, and invalid alignment handling.
