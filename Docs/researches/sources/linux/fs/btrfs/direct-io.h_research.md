# Research: sources/linux/fs/btrfs/direct-io.h

## Purpose
This header declares the Btrfs direct I/O interface. It exposes initialization, teardown, direct write, and direct read entry points to the rest of the filesystem.

## Important APIs and Data Structures
The header forward-declares `struct kiocb` and declares `btrfs_init_dio()`, `btrfs_destroy_dio()`, `btrfs_direct_write()`, and `btrfs_direct_read()`. The read and write APIs consume kernel I/O control blocks and `struct iov_iter` buffers.

## Control Flow
Filesystem initialization calls `btrfs_init_dio()` to prepare direct-I/O bio resources and teardown calls `btrfs_destroy_dio()`. File operation paths call `btrfs_direct_write()` or `btrfs_direct_read()` when direct I/O is requested; the implementation may complete direct I/O, return an error, or internally fall back to buffered I/O for writes and zero direct-read eligibility for reads.

## Dependencies
The interface depends on Linux type definitions and the kernel `kiocb`/`iov_iter` I/O abstractions supplied by including users.

## Integration Points
Btrfs file read/write iter code includes this header to reach direct I/O helpers. Mount/module lifecycle code includes it to initialize and destroy the direct-I/O bio set.

## Risks
Callers must initialize the direct-I/O subsystem before issuing direct I/O. The write helper may perform buffered fallback, so caller accounting must use its returned byte count rather than assuming all bytes were submitted as direct bios.

## Test and Build Signals
Build signals include unresolved references from Btrfs file operations or lifecycle code if signatures drift. Runtime signals include successful direct read/write xfstests and clean module/filesystem teardown without bioset leaks.
