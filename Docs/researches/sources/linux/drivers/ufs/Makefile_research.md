# Research: sources/linux/drivers/ufs/Makefile

## Purpose
This Makefile connects the top-level UFS Kconfig symbol to the UFS core and host subdirectories.

## Important APIs/Data Structures
- `obj-$(CONFIG_SCSI_UFSHCD) += core/ host/` is the only build rule.
- The comment documents that link order matters: `ufshcd-core` must initialize before vendor host drivers.

## Control Flow
When `CONFIG_SCSI_UFSHCD` is enabled, kbuild descends first into `core/` and then into `host/`. When disabled, neither subtree is built from this Makefile.

## Dependencies
The only direct dependency is the Kconfig symbol `CONFIG_SCSI_UFSHCD`. The downstream objects and optional feature objects are selected by subdirectory Makefiles.

## Integration Points
It integrates the UFS directory into the kernel build graph and enforces ordering between the generic core and vendor-specific host controller drivers.

## Risks
Reordering the subdirectories can break host-driver linkage or initialization because host drivers expect core symbols and setup to be available first. Adding direct objects here would bypass the core/host split.

## Test/Build Signals
A build with `CONFIG_SCSI_UFSHCD=y` or `m` should show kbuild entering both `drivers/ufs/core` and `drivers/ufs/host`; a disabled build should omit both.
