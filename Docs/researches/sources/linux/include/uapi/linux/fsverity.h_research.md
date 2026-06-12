# Research: sources/linux/include/uapi/linux/fsverity.h

## Purpose
This header defines the fs-verity userspace ABI for enabling per-file Merkle-tree verification, measuring file digests, and reading verity metadata.

## Important APIs/Data Structures
Constants define hash algorithms `FS_VERITY_HASH_ALG_SHA256` and `FS_VERITY_HASH_ALG_SHA512`, metadata types, and ioctl numbers. `struct fsverity_enable_arg` supplies version, hash algorithm, block size, salt, and optional signature pointers. `struct fsverity_digest`, `fsverity_descriptor`, `fsverity_formatted_digest`, and `fsverity_read_metadata_arg` describe measurement and metadata formats.

## Control Flow
Userspace enables verity on a file, optionally with salt/signature, then later measures the digest or reads Merkle tree, descriptor, or signature metadata. The filesystem enforces verification on reads after verity is enabled.

## Dependencies
It includes `linux/ioctl.h` and `linux/types.h`.

## Integration Points
It integrates with verity-capable filesystems, package managers, signature verification, measured boot/integrity systems, and read-only content validation.

## Risks
File digest computation depends on exact descriptor layout and zeroed reserved fields. Flexible arrays require correct buffer sizing. Enabling verity is a persistent file state change.

## Test/Build Signals
Signals include fs-verity selftests, filesystem verity xfstests, digest/signature compatibility tests, metadata read tests, and UAPI header compilation.
