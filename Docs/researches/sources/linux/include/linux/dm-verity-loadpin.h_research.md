# Research: sources/linux/include/linux/dm-verity-loadpin.h

## Purpose
This header connects dm-verity root digest trust with LoadPin-style checks. It allows callers to decide whether a block device is trusted based on known dm-verity root digests.

## Important APIs/Data Structures
`struct dm_verity_loadpin_trusted_root_digest` stores a root digest byte array and list node. The global `dm_verity_loadpin_trusted_root_digests` list is exported when the feature is enabled. `dm_verity_loadpin_is_bdev_trusted()` checks a `struct block_device`.

## Control Flow
When configured, trusted root digests are registered in the global list and callers check a block device against those dm-verity roots. Without the configuration, the inline trust check always returns `false`.

## Dependencies
It depends on block-device objects, list management, and `CONFIG_DM_VERITY_VERIFY_ROOTHASH_SIG`.

## Integration Points
The integration point is security policy code that wants LoadPin trust to follow dm-verity protected storage rather than only a fixed filesystem source.

## Risks
Digest list management is security sensitive. A disabled configuration silently makes all block devices untrusted through this API, so callers must keep fallback policy explicit.

## Test/Build Signals
Signals include builds with and without root-hash signature support, trusted and untrusted dm-verity devices, digest-list population, and policy behavior when the stub returns false.
