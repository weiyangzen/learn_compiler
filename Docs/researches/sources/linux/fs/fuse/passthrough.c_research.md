# Research: sources/linux/fs/fuse/passthrough.c

## Purpose
Implements FUSE passthrough operations that redirect read, write, splice, and mmap calls to a backing file while preserving FUSE-visible attribute updates and credential context.

## Important APIs and Data Structures
- `fuse_passthrough_read_iter()`, `fuse_passthrough_write_iter()`, `fuse_passthrough_splice_read()`, `fuse_passthrough_splice_write()`, and `fuse_passthrough_mmap()` are the file-operation helpers.
- `fuse_passthrough_open()` resolves a FUSE-provided backing id into a per-open backing file and stores it in `ff->passthrough`.
- `fuse_passthrough_release()` drops the backing file and credential references.
- `struct backing_file_ctx` carries the FUSE credential plus callbacks for access-time invalidation and write attribute update.
- `struct fuse_backing` is looked up by backing id and supplies the underlying path and credentials.

## Control Flow
Read and mmap operations build a backing-file context with the FUSE file credential and an accessed callback, then call the corresponding `backing_file_*` helper. Write and splice-write operations lock the FUSE inode, call into the backing file, and use `fuse_passthrough_end_write()` to update FUSE write attributes.

Open validates a positive backing id, looks up the registered backing object, opens a per-FUSE-file backing file with `backing_file_open()`, stores the backing file and credential on `struct fuse_file`, and returns the backing object with an elevated reference for inode-level I/O mode ownership. Release closes the per-open backing file and drops the credential.

## Dependencies
Depends on FUSE file state from `fuse_i.h`, Linux backing-file helpers, splice plumbing, inode locking, and backing-id lookup/reference helpers supplied elsewhere in FUSE.

## Integration Points
`iomode.c` calls `fuse_passthrough_open()` only after server open flags request passthrough and then installs the returned backing reference on the inode's uncached mode. The FUSE file operation table can route actual I/O methods here when `ff->passthrough` is present.

## Risks
Backing operations run with delegated credentials; stale or missing credential references would be a security and lifetime problem. Writes must update FUSE-side size/mtime/ctime state or subsequent cache and getattr results can be wrong. Locking the FUSE inode around writes serializes metadata updates but also means passthrough write latency can hold the inode lock.

## Test and Build Signals
Build signals include `CONFIG_FUSE_PASSTHROUGH`, `backing_file_*` APIs, and `fuse_backing_lookup()`. Runtime signals include debug logs with backing file pointers, successful passthrough read/write/splice/mmap behavior, attribute invalidation after reads, and FUSE attribute updates after writes.
