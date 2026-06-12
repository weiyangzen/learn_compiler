# Research: sources/linux/fs/coda/symlink.c

## Purpose
This file implements address-space operations for Coda symlink contents. It retrieves symlink targets from Venus on page-cache reads.

## Important APIs/Data Structures
- `coda_symlink_filler()` is the `.read_folio` handler.
- `coda_symlink_aops` exports the symlink address-space operation table.
- `struct coda_inode_info` supplies the Coda FID needed for `venus_readlink()`.

## Control Flow
When VFS needs a symlink page, `coda_symlink_filler()` gets the host inode from the folio mapping, maps the folio address, requests up to `PAGE_SIZE` bytes from Venus with `venus_readlink()`, and completes the folio with success status based on the upcall result.

## Dependencies
It depends on Coda protocol declarations, pseudo-device/upcall declarations, and Coda inode conversion helpers. Actual symlink target retrieval is implemented in `upcall.c`.

## Integration Points
Coda symlink inodes use this address-space operations table through inode setup code elsewhere in the Coda filesystem. It integrates VFS page-cache symlink reads with the Venus cache manager.

## Risks
The target buffer is a raw page-sized folio address; `venus_readlink()` must clamp and NUL-terminate safely. Errors are reported through `folio_end_read()`, so callers depend on page-cache error propagation rather than direct string return from this file.

## Test/Build Signals
Tests should create and read Coda symlinks, cover long targets near `PAGE_SIZE`, and verify failed Venus readlink requests result in failed folio reads.
