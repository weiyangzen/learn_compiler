# Research: sources/linux/drivers/ufs/core/Kconfig

## Purpose
This Kconfig file defines optional UFS core features: BSG UPIU passthrough, inline crypto support, fault injection, and hardware monitoring.

## Important APIs/Data Structures
- `SCSI_UFS_BSG` selects `BLK_DEV_BSGLIB` and enables the `ufs-bsg` device node.
- `SCSI_UFS_CRYPTO` depends on `BLK_INLINE_ENCRYPTION` and enables UFS crypto engine integration.
- `SCSI_UFS_FAULT_INJECTION` depends on `FAULT_INJECTION` and enables error/timeout injection hooks.
- `SCSI_UFS_HWMON` depends on compatible HWMON availability and enables UFS temperature monitoring.

## Control Flow
These options are visible only under the parent `SCSI_UFSHCD` menu sourced by the top-level UFS Kconfig. Their values are consumed by the core Makefile and feature headers to include real implementations or no-op inline fallbacks.

## Dependencies
The feature options depend on block BSG library, inline encryption, generic fault injection, and hwmon subsystems. Each option is also implicitly tied to the UFS host controller core being enabled.

## Integration Points
The symbols map directly to `ufs_bsg.o`, `ufshcd-crypto.o`, `ufs-fault-injection.o`, and `ufs-hwmon.o` in `sources/linux/drivers/ufs/core/Makefile`, and to conditional declarations in their headers.

## Risks
Incorrect dependencies can allow invalid combinations, such as crypto without block inline encryption or hwmon without hwmon support. Since these are bool options, feature code is linked into the UFS core rather than provided as separately loadable modules.

## Test/Build Signals
Use matrix builds enabling and disabling each symbol. Expected signals are successful object inclusion in `ufshcd-core` and correct no-op fallback compilation from headers when an option is disabled.
