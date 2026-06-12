# Research: sources/linux/drivers/vdpa/pds/debugfs.c

## Purpose
This file implements debugfs diagnostics for the PDS vDPA driver. It exposes management identity, virtio config, negotiated features, status bits, and per-virtqueue state.

## Important APIs/Data Structures
Public helpers are `pds_vdpa_debugfs_create`, `pds_vdpa_debugfs_destroy`, `pds_vdpa_debugfs_add_pcidev`, `pds_vdpa_debugfs_add_ident`, `pds_vdpa_debugfs_add_vdpadev`, `pds_vdpa_debugfs_del_vdpadev`, and `pds_vdpa_debugfs_reset_vdpadev`. Show handlers include `identity_show`, `config_show`, and `vq_show`. Feature and status printing are centralized in `print_feature_bits_all` and `print_status_bits`.

## Control Flow
Module init creates the top-level directory. Auxiliary probe adds a PCI-device directory and identity file. When a vDPA device is added, `pds_vdpa_debugfs_add_vdpadev` creates a config file and one `vqNN` file per active queue. Device deletion resets debugfs by removing the full PCI subtree and rebuilding only the identity baseline.

## Dependencies
The file depends on debugfs, seq_file show helpers, virtio net config layout, PDS auxiliary/device state, and `vp_modern_get_status` for device status reads.

## Integration Points
`aux_drv.c` owns root creation/destruction and PCI-device baseline entries. `vdpa_dev.c` adds and resets vDPA-device-specific entries when netlink creates or deletes a device. The displayed values come from `pds_vdpa_aux`, `pds_vdpa_device`, and `pds_vdpa_vq_info`.

## Risks
Debugfs removal is coarse: per-device entries are not individually tracked, so reset removes and rebuilds the subtree. Show functions read live device state without heavy synchronization, making them diagnostic rather than transactional. Feature-name printing is explicit and can fall back to `bit_N` for unknown bits.

## Test/Build Signals
Runtime signal is the presence of a `pds_vdpa` debugfs root with PCI directories, `identity`, `config`, and `vqNN` files. Build success requires `CONFIG_DEBUG_FS` support in the kernel environment and correct visibility of PDS/virtio structures.
