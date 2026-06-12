# Research: sources/linux/fs/ecryptfs/mmap.c

## Purpose
This file provides eCryptfs address-space operations for reading, writing, encrypting, decrypting, and mapping cached file folios between the upper decrypted inode and the lower encrypted file. It is the core page-cache bridge for file data.

## Important APIs/Data Structures
Important functions include `ecryptfs_writepages`, `ecryptfs_read_folio`, `ecryptfs_write_begin`, `ecryptfs_write_end`, `ecryptfs_write_inode_size_to_metadata`, and `ecryptfs_bmap`. It uses `struct ecryptfs_crypt_stat` to decide encrypted, encrypted-view, xattr-metadata, and header-metadata behavior. The exported `ecryptfs_aops` installs the address-space callbacks.

## Control Flow
Writeback iterates dirty folios and calls `ecryptfs_encrypt_page` before unlocking each folio. Reads dispatch by crypt state: unencrypted files read lower data directly, encrypted-view files either copy lower encrypted bytes or synthesize a header from xattrs, and normal encrypted reads call `ecryptfs_decrypt_page`. Write begin allocates or finds the target folio, populates it from lower storage or decrypted contents when necessary, and zero-fills holes created by extending writes. Write end writes unencrypted data directly to the lower file or encrypts the folio, updates upper size, and writes size metadata to either the file header or xattr.

## Dependencies
The file relies on folio/page-cache APIs, writeback iteration, xattr helpers, lower-file read/write helpers from `read_write.c`, cryptographic transforms in the eCryptfs core, and VFS inode size/stat propagation utilities.

## Integration Points
`ecryptfs_aops` is attached to eCryptfs regular file mappings by inode setup code outside this file. The metadata size writers integrate with mount/inode crypt state and are called after encrypted file growth. Lower filesystem access is routed through `ecryptfs_read_lower_page_segment` and `ecryptfs_write_lower_page_segment`.

## Risks
The encrypted-view path must keep virtual header contents consistent with xattr metadata and lower encrypted data. Hole zeroing and partial-page writes are subtle because encrypted folios must be decrypted or initialized before modification. The file comments note that the `dirty_folio` buffer-head fallback is imperfect and tied to `CONFIG_BLOCK`.

## Test/Build Signals
Build signals include successful compilation under `CONFIG_BLOCK` and non-block configurations. Runtime tests should cover encrypted and plaintext passthrough reads, partial writes, file extension with holes, metadata-in-xattr mounts, encrypted-view reads, writeback error propagation through `mapping_set_error`, and bmap behavior.
