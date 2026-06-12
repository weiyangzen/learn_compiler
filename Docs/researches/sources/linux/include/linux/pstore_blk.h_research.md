# Research: sources/linux/include/linux/pstore_blk.h

## Purpose
Declares the block-device pstore backend registration and configuration interface.

## Important APIs/Data Structures
`struct pstore_device_info` combines frontend flags with a `pstore_zone_info`. `struct pstore_blk_config` stores target device name and per-frontend sizes. APIs are `register_pstore_device()`, `unregister_pstore_device()`, and `pstore_blk_get_config()`.

## Control Flow
A backend fills `pstore_device_info` and registers it. Configuration is copied out through `pstore_blk_get_config()` for consumers that need the selected block device and size layout.

## Dependencies
Includes types, `linux/pstore.h`, and `linux/pstore_zone.h`.

## Integration Points
Block pstore drivers bridge storage devices into the pstore/zone abstraction and generic pstore frontends.

## Risks
Incorrect size partitioning can truncate crash records or overlap zones. Backend flags must match supported frontends.

## Test/Build Signals
Build pstore block support and validate configuration retrieval, registration/unregistration, and frontend writes to each configured region.
