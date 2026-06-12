# Research: sources/linux/drivers/vdpa/vdpa_user/Makefile

## Purpose
This Makefile defines the VDUSE driver composite object for vDPA user-space devices.

## Important APIs/Data Structures
It sets `vduse-y := vduse_dev.o iova_domain.o` and builds `vduse.o` when `CONFIG_VDPA_USER` is enabled.

## Control Flow
There is no runtime control flow. Kbuild links VDUSE device logic and IOVA-domain support into the `vduse` module/object under the `CONFIG_VDPA_USER` symbol.

## Dependencies
The Makefile depends on Kbuild composite-object rules and the `CONFIG_VDPA_USER` Kconfig symbol. Source dependencies include vDPA, VDUSE character/device logic, IOVA, vhost IOTLB, and DMA mapping helpers.

## Integration Points
`iova_domain.o` supplies mapping and bounce-buffer services to `vduse_dev.o`; together they expose user-space vDPA device support through the VDUSE driver.

## Risks
If either component is omitted, VDUSE cannot provide both device control and DMA/IOTLB backing. Object renames or dependency changes must be reflected here.

## Test/Build Signals
Build success under `CONFIG_VDPA_USER` should produce `vduse.o`/module. Link errors would likely indicate missing cross-object symbols between `vduse_dev.o` and `iova_domain.o`.
