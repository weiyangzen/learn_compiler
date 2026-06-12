# Research: sources/linux/drivers/ufs/core/ufs-sysfs.h

## Purpose
This header declares the UFS sysfs node lifecycle and exports SCSI-device attribute groups for unit and LUN-specific attributes.

## Important APIs/Data Structures
- `ufs_sysfs_add_nodes(struct device *dev)` and `ufs_sysfs_remove_nodes(struct device *dev)` manage controller-level sysfs groups.
- `ufs_sysfs_unit_descriptor_group` and `ufs_sysfs_lun_attributes_group` are exported attribute-group objects used for SCSI device/LUN sysfs integration.

## Control Flow
The header has no executable logic. It gives core and SCSI integration code stable symbols for creating and removing UFS sysfs groups.

## Dependencies
It depends on Linux sysfs types and forward-declares `struct device`.

## Integration Points
The declarations correspond to implementations in `ufs-sysfs.c` and are consumed by UFS host setup/teardown code and SCSI device configuration.

## Risks
Because the exported groups are global const objects, name or type changes ripple into SCSI device setup. There are no stubs here, so `ufs-sysfs.o` is always part of the core build.

## Test/Build Signals
The always-on `ufshcd-core-y` membership for `ufs-sysfs.o` should satisfy these declarations. Runtime checks are sysfs group creation/removal on UFS controller probe and removal.
