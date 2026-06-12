# Research: sources/linux/security/ipe/ipe.c
## Purpose
This file is the IPE LSM entry point. It defines blob sizes, blob accessors, LSM identity, hook registration, boot policy loading, and securityfs initialization linkage.

## Important APIs/Data Structures
- `ipe_enabled` records successful LSM initialization.
- `ipe_blobs` reserves per-superblock, optional per-block-device, and optional per-inode security blob space.
- `ipe_sb()`, `ipe_bdev()`, and `ipe_inode()` access IPE portions of LSM blobs.
- `ipe_hooks[]` lists all registered LSM hooks.
- `DEFINE_LSM(ipe)` registers init, blob sizes, and fs initcall.

## Control Flow
During LSM init, `ipe_init()` registers hooks, marks IPE enabled, and if a generated boot policy string exists, parses it and assigns it as the active policy under RCU. Later, the LSM framework calls `ipe_init_securityfs()` through the `initcall_fs` slot.

## Dependencies
The file depends on LSM infrastructure, UAPI LSM IDs, generated `ipe_boot_policy`, policy creation, active policy state from `eval.c`, and hook implementations.

## Integration Points
This is the registration point connecting all IPE modules to the kernel LSM framework. Blob accessors are used by hooks and evaluator context builders.

## Risks
Blob accessor pointer arithmetic must match the LSM blob allocation model and configured sizes. If boot policy parsing fails, IPE initialization returns an error. `ipe_enabled` gates securityfs creation.

## Test/Build Signals
Signals include IPE appearing as an active LSM, hooks firing, securityfs creation, boot policy activation when configured, and successful builds with optional blob providers enabled/disabled.
