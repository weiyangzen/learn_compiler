# Research: sources/linux/drivers/vdpa/vdpa.c

## Purpose
This file implements the core vDPA bus and generic netlink management interface. It provides device allocation/registration, driver registration, management-device registration, config access serialization, device creation/deletion via netlink, config dumps, and vendor queue stats plumbing.

## Important APIs/Data Structures
Global state includes `mdev_head`, `vdpa_dev_lock`, and `vdpa_index_ida`. Exported APIs include `vdpa_set_status`, `__vdpa_alloc_device`, `_vdpa_register_device`, `vdpa_register_device`, `_vdpa_unregister_device`, `vdpa_unregister_device`, `__vdpa_register_driver`, `vdpa_unregister_driver`, `vdpa_mgmtdev_register`, `vdpa_mgmtdev_unregister`, `vdpa_get_config`, and `vdpa_set_config`. The netlink family is `vdpa_nl_family`.

## Control Flow
`vdpa_init` registers the bus and generic netlink family. Device allocation initializes the embedded `struct device`, assigns an IDA index, stores config/map ops, groups/address-space metadata, and optional VA mode. Registration adds the device to the vDPA bus under `vdpa_dev_lock`; management registration adds a `vdpa_mgmt_dev` to the global list. Netlink `DEV_NEW` parses requested name, features, MAC, MTU, and queue pairs, validates management-device support and class ambiguity, then calls `mdev->ops->dev_add`. Netlink get/dump paths fill management/device/config information and dispatch net/block-specific config formatting.

## Dependencies
The file depends on Linux device/bus APIs, generic netlink, virtio IDs/config structures, vDPA public headers, IDA, locks, and optional driver-provided `vdpa_config_ops`.

## Integration Points
Hardware and simulator drivers allocate/register vDPA devices through this core and register management devices for netlink provisioning. User space interacts through the `vdpa` generic netlink family. vhost/vdpa drivers bind on the `vdpa` bus and consume `vdpa_config_ops`.

## Risks
Locking is central: `vdpa_dev_lock` protects management and device-level operations, while each vDPA device has `cf_lock` for config serialization. `_vdpa_register_device` and `_vdpa_unregister_device` must be called only while the management lock is already held. Netlink feature validation for multi-class management devices intentionally rejects ambiguous per-device features. Config reads before features are valid force a legacy zero-feature path.

## Test/Build Signals
Core initialization success registers the `vdpa` bus and netlink family. Runtime signals include `vdpa mgmtdev show`, `vdpa dev add/del/show`, `vdpa dev config show`, and vendor stats commands. Build failures typically indicate mismatches with UAPI `vdpa.h`, virtio config structures, or `vdpa_config_ops` fields.
