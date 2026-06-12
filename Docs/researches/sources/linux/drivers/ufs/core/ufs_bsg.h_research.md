# Research: sources/linux/drivers/ufs/core/ufs_bsg.h

## Purpose
This header exposes optional UFS BSG device registration and removal helpers with no-op fallbacks when BSG support is not configured.

## Important APIs/Data Structures
- `ufs_bsg_probe(struct ufs_hba *hba)` creates the UFS BSG queue/device when `CONFIG_SCSI_UFS_BSG` is enabled.
- `ufs_bsg_remove(struct ufs_hba *hba)` removes that queue/device.
- Inline disabled versions return success for probe and do nothing for remove.

## Control Flow
Callers can invoke BSG lifecycle hooks unconditionally. Preprocessor selection either links to `ufs_bsg.c` or compiles no-op fallback code.

## Dependencies
The real implementation depends on the block SCSI generic library, SCSI host devices, and UFS host internals. The header itself only forward-declares `struct ufs_hba`.

## Integration Points
Used by UFS host probe/remove paths to expose a userspace passthrough endpoint named like `ufs-bsgN` when enabled.

## Risks
The fallback returning success means higher-level probe code will not know that BSG is disabled, which is intentional but makes feature detection dependent on config and device-node presence.

## Test/Build Signals
Build with `CONFIG_SCSI_UFS_BSG=y` to verify `ufs_bsg.o` linkage and userspace node creation; build with it disabled to verify callers compile against inline stubs.
