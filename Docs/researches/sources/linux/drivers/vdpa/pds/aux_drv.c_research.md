# Research: sources/linux/drivers/vdpa/pds/aux_drv.c

## Purpose
This file registers the PDS vDPA auxiliary-bus driver and turns a PDS auxiliary VF device into a vDPA management device. It is the module entry/exit and discovery layer for the PDS vDPA implementation.

## Important APIs/Data Structures
The file defines an `auxiliary_driver` named with `PDS_DEV_TYPE_VDPA_STR`, an auxiliary ID table matching `PDS_VDPA_DEV_NAME`, and `pds_vdpa_device_id_check` for validating Pensando vDPA VFs. It allocates `struct pds_vdpa_aux`, which carries the PDS auxiliary device, virtio modern PCI mapping, management device, interrupt count, debugfs dentry, and active vDPA device pointer.

## Control Flow
Module init creates the driver debugfs root and registers the auxiliary driver. Probe allocates `pds_vdpa_aux`, records the VF id, fetches management identity via `pds_vdpa_get_mgmt_info`, probes virtio modern PCI config with `vp_modern_probe`, registers the vDPA management device, and creates debugfs entries. Remove unregisters the management device, releases vDPA IRQs, removes virtio modern resources, deletes debugfs state, and frees the auxiliary object.

## Dependencies
This file depends on the auxiliary bus, PCI VF metadata, PDS auxiliary/adminq infrastructure, virtio PCI modern helpers, debugfs helpers, and the management/device code in `vdpa_dev.c`.

## Integration Points
The vDPA core enters through `vdpa_mgmtdev_register`; later netlink `VDPA_CMD_DEV_NEW` requests call the management ops installed by `pds_vdpa_get_mgmt_info`. Debugfs setup here is expanded by `vdpa_dev.c` when an actual vDPA device is added.

## Risks
Probe failure paths must unwind in the reverse order of setup, including PCI IRQ vectors allocated indirectly during virtio probing. Remove calls `pds_vdpa_release_irqs(vdpa_aux->pdsv)`, so it must tolerate no active device. Device-id validation is strict to Pensando vDPA VFs.

## Test/Build Signals
Runtime success appears as a registered auxiliary driver, a registered management device, and debugfs directories under the PDS vDPA root. Probe logs show virtio config probing or management registration failures when dependencies are missing.
