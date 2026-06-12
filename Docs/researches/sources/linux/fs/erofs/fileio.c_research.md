# Research: sources/linux/fs/erofs/fileio.c

## Purpose
This file implements EROFS file-backed image IO for reading filesystem data from backing files without loop devices.

## Important APIs/Data Structures
Important exported APIs are `erofs_fileio_bio_alloc`, `erofs_fileio_submit_bio`, and `erofs_fileio_aops`. Internal structures include `struct erofs_fileio_rq` for bio plus kiocb state and `struct erofs_fileio` for mapping scan state.

## Control Flow
For bio-style compressed or lower-level reads, allocation builds a read bio backed by inline bvecs and a kiocb targeting the backing file. Submission converts bio vectors into an iov_iter, optionally sets direct IO, runs `vfs_iocb_iter_read` under the backing file credentials, and completes synchronously or through `ki_complete`. For page-cache reads, `erofs_fileio_scan_folio` maps each folio range, copies inline metadata directly, zero-fills holes, or batches mapped ranges into backing-file read requests, splitting online folio completions for attached bios. Read_folio and readahead scan one or more folios and submit the pending request.

## Dependencies
The file depends on EROFS block/device mapping, online folio completion helpers from `data.c`, VFS backing-file reads, credential scoping, bio helpers, and optional direct IO mount state.

## Integration Points
`erofs_get_aops` selects `erofs_fileio_aops` when `CONFIG_EROFS_FS_BACKED_BY_FILE` is enabled and the superblock has a backing file. Compression code can also allocate fileio bios through the exported functions.

## Risks
Completion must reconcile kiocb return sizes with bio sizes; short reads become `-EIO`. Folio split/end accounting must stay balanced across inline, hole, and async file-read segments. Backing files may not support direct IO even when requested.

## Test/Build Signals
Tests should mount file-backed images, read inline and mapped data, exercise readahead, direct-IO-on-backing-file mode, short backing reads, holes, multi-device file-backed data, and compressed data paths that use fileio bios.
