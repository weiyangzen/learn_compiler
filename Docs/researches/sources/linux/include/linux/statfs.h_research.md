# Research: sources/linux/include/linux/statfs.h

## Purpose
This header defines kernel-internal filesystem statistics data, statfs mount flags, and helpers for filesystem IDs.

## Important APIs/Data Structures
The central data structure is `struct kstatfs`. Important APIs and helpers are `vfs_get_fsid()`, `u64_to_fsid()`, and `uuid_to_fsid()`. Important flags include `ST_RDONLY`, `ST_NOSUID`, `ST_NODEV`, `ST_NOEXEC`, `ST_SYNCHRONOUS`, `ST_VALID`, `ST_MANDLOCK`, `ST_NOATIME`, `ST_NODIRATIME`, `ST_RELATIME`, and `ST_NOSYMFOLLOW`.

## Control Flow
Filesystems fill `kstatfs` fields for block counts, file counts, filesystem type, name length, fragment size, and flags. `uuid_to_fsid()` folds a 16-byte UUID into a 64-bit fsid using little-endian 64-bit XOR and `u64_to_fsid()`.

## Dependencies
It depends on kernel types, architecture statfs definitions, byteorder helpers, and VFS dentries.

## Integration Points
The VFS statfs path and filesystem implementations use this header to report filesystem capacity and mount-flag state to internal and UAPI conversion code.

## Risks
Risks include incorrect fsid derivation, missing `ST_VALID` when flags are meaningful, overflow or sign issues in block counts, and divergence from mount flag semantics where exceptions are documented.

## Test/Build Signals
Signals include statfs syscall tests, filesystem-specific capacity reporting, UUID-to-fsid stability tests, and mount option tests for read-only, noexec, nodev, noatime, relatime, and nosymfollow flags.
