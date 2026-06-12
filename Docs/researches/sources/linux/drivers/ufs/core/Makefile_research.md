# Research: sources/linux/drivers/ufs/core/Makefile

## Purpose
This Makefile builds the UFS core aggregate object and conditionally includes optional feature objects.

## Important APIs/Data Structures
- `obj-$(CONFIG_SCSI_UFSHCD) += ufshcd-core.o` declares the aggregate UFS core object.
- `ufshcd-core-y` always includes `ufshcd.o`, `ufs-sysfs.o`, `ufs-mcq.o`, and `ufs-txeq.o`.
- Conditional additions include `ufs-rpmb.o`, `ufs-debugfs.o`, `ufs_bsg.o`, `ufshcd-crypto.o`, `ufs-fault-injection.o`, and `ufs-hwmon.o`.

## Control Flow
kbuild constructs `ufshcd-core.o` from always-on and feature-selected members. The aggregate is built only when `CONFIG_SCSI_UFSHCD` is enabled.

## Dependencies
It depends on `CONFIG_SCSI_UFSHCD`, `CONFIG_RPMB`, `CONFIG_DEBUG_FS`, `CONFIG_SCSI_UFS_BSG`, `CONFIG_SCSI_UFS_CRYPTO`, `CONFIG_SCSI_UFS_FAULT_INJECTION`, and `CONFIG_SCSI_UFS_HWMON`.

## Integration Points
This is the build-time integration point for the reports in `drivers/ufs/core`: sysfs, MCQ, TX EQ, RPMB, debugfs, BSG, crypto, fault injection, and hwmon all become part of `ufshcd-core`.

## Risks
Object membership must stay aligned with header fallbacks and Kconfig dependencies. Missing an object causes unresolved symbols when a feature is enabled; including an object unconditionally can create dependency failures in minimal builds.

## Test/Build Signals
Build matrix coverage should confirm `ufshcd-core.o` links with each optional symbol enabled and disabled. Link failures around `ufs_bsg_probe`, `ufshcd_crypto_*`, `ufs_hwmon_*`, or `ufs_debugfs_*` indicate Makefile/header mismatch.
