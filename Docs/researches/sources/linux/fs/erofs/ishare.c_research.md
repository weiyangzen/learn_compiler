# Research: sources/linux/fs/erofs/ishare.c

## Purpose
This file implements experimental EROFS page-cache sharing among regular inodes with identical content fingerprints.

## Important APIs/Data Structures
Public APIs include `erofs_init_ishare`, `erofs_exit_ishare`, `erofs_ishare_fill_inode`, `erofs_ishare_free_inode`, `erofs_real_inode`, and exported `erofs_ishare_fops`. Important state includes a global anonymous mount, fingerprint data from xattrs, shared anonymous inodes, real inode lists, and per-shared-inode spinlocks.

## Control Flow
Initialization mounts the anonymous EROFS filesystem and sets up backing-device info. When a real inode is filled, `erofs_ishare_fill_inode` obtains non-fscache aops, builds a fingerprint including domain context, hashes it with xxhash, and uses `iget5_locked` on the anonymous mount to find or create a shared inode. It validates aops and size for existing shared inodes, links the real inode into the shared inode's list, and stores the shared inode pointer. File open creates a backing file pointing at the shared inode mapping; read iter clones the caller kiocb to the backing file and uses `filemap_read`; mmap swaps the VMA file to the backing file after security checks. `erofs_real_inode` maps a shared anonymous inode back to any live real inode for data mapping.

## Dependencies
The file depends on xxhash, security mmap hooks, anonymous filesystem mounting from EROFS infrastructure, xattr fingerprint generation, backing-file helpers, spinlocks, and VFS file/mmap/read APIs.

## Integration Points
`erofs_fill_inode` switches regular files to `erofs_ishare_fops` when this helper succeeds. Data read paths call `erofs_real_inode` so shared mappings can still access real inode metadata and devices.

## Risks
Fingerprint collisions or incomplete fingerprints could share cache between non-identical data, so size and aops checks are additional safeguards. The real-inode list must never be empty when resolving shared inodes. O_DIRECT is rejected because the shared page-cache path is buffered-only.

## Test/Build Signals
Tests should enable page-cache sharing, mount images with identical fingerprints, verify shared buffered reads and mmap, reject O_DIRECT, confirm cleanup removes real inode list entries, and exercise collision-like size or aops mismatch cases.
