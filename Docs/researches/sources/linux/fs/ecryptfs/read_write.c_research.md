# Research: sources/linux/fs/ecryptfs/read_write.c

## Purpose
This file contains lower-file read/write primitives and a higher-level `ecryptfs_write` helper that writes arbitrary byte ranges through the eCryptfs page cache while preserving encryption, zero-fill, and file-size metadata semantics.

## Important APIs/Data Structures
Public helpers are `ecryptfs_write_lower`, `ecryptfs_write_lower_page_segment`, `ecryptfs_write`, `ecryptfs_read_lower`, and `ecryptfs_read_lower_page_segment`. The code uses `struct ecryptfs_inode_info` through `ecryptfs_inode_to_private`, lower `struct file` handles, folios, and `struct ecryptfs_crypt_stat`.

## Control Flow
`ecryptfs_write_lower` writes bytes to the lower file with `kernel_write` and marks the upper inode dirty. Page-segment helpers compute byte offsets from folio index and page offset, kmap the folio, and call lower read/write routines. `ecryptfs_write` starts at either the requested offset or current EOF when filling holes, walks page by page, reads the upper mapping folio, zero-fills hole regions or fresh page tails, copies requested data when the write position reaches the request, flushes dcache, marks the folio uptodate, and either encrypts the page or writes plaintext to the lower file.

## Dependencies
The implementation depends on eCryptfs inode private state, lower-file VFS `kernel_read` and `kernel_write`, folio mapping helpers, signal checking through `fatal_signal_pending`, and metadata size updates from `mmap.c`.

## Integration Points
These helpers are used by eCryptfs address-space operations, metadata writers, truncate-like flows, and cryptographic page routines that need direct lower-file IO. `ecryptfs_write` is the generic byte-range writer for internal operations that must route through the encrypted mapping.

## Risks
The plaintext branch in `ecryptfs_write` passes `data_offset` as the lower write size, which is cumulative rather than the current segment length and is therefore a point requiring close review in this tree. Interrupt handling can return partial progress without explicit byte count. Correctness depends on `lower_file` lifetime being valid in inode private state.

## Test/Build Signals
Useful signals include byte-range writes across page boundaries, sparse writes beyond EOF, interrupted writes, encrypted and unencrypted lower storage checks, lower-file absence returning `-EIO`, and metadata size updates after file extension.
