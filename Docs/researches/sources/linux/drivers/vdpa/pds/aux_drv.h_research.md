# Research: sources/linux/drivers/vdpa/pds/aux_drv.h

## Purpose
This header defines the shared auxiliary-driver state for the AMD/Pensando PDS vDPA driver. It is the common contract between auxiliary-bus probe/remove, management-device setup, virtio PCI modern access, debugfs, and vDPA device operations.

## Important APIs/Data Structures
`PDS_VDPA_DRV_DESCRIPTION` supplies the module description string, and `PDS_VDPA_DRV_NAME` aliases `KBUILD_MODNAME`. `struct pds_vdpa_aux` stores the parent `pds_auxiliary_dev`, embedded `vdpa_mgmt_dev`, active `pds_vdpa_device`, firmware identity block `pds_vdpa_ident`, VF id, debugfs dentry, `virtio_pci_modern_device`, and number of allocated interrupts.

## Control Flow
The header has no executable control flow. Its structure is populated in `aux_drv.c` during auxiliary probe, enriched by `pds_vdpa_get_mgmt_info`, used by `vdpa_dev.c` for actual device creation and vDPA callbacks, and consumed by `debugfs.c` for introspection.

## Dependencies
The header depends on `linux/virtio_pci_modern.h` and PDS types included by users of the header. It assumes `struct pds_auxiliary_dev`, `struct pds_vdpa_ident`, `struct pds_vdpa_device`, `struct vdpa_mgmt_dev`, and debugfs dentry definitions are visible where needed.

## Integration Points
This is the glue object linking the PDS core auxiliary device to the generic vDPA management interface. The embedded `vd_mdev` is the path from PDS vDPA code to modern virtio PCI config operations.

## Risks
Because `pds_vdpa_aux` owns pointers to both management and active vDPA device state, lifetime ordering matters: management unregister, IRQ release, virtio removal, debugfs removal, and `kfree` must happen in a safe sequence.

## Test/Build Signals
Compile success verifies that all users agree on the struct layout and required forward declarations/includes. Runtime state can be inspected indirectly through PDS debugfs identity/config files and management-device listings.
