# Research: sources/linux/drivers/vdpa/pds/vdpa_dev.c

## Purpose
This file implements the PDS vDPA device and management-device operations. It turns a discovered PDS VF into a virtio-net vDPA device with queue setup, feature negotiation, config access, interrupts, reset handling, event notification, and device provisioning.

## Important APIs/Data Structures
The central structures are `struct pds_vdpa_device` and its per-queue `struct pds_vdpa_vq_info`. The `pds_vdpa_ops` table implements `vdpa_config_ops`. The management ops `pds_vdpa_mgmt_dev_ops` provide `dev_add` and `dev_del`. `pds_vdpa_get_mgmt_info` fills the management device from firmware identity data.

## Control Flow
Device add rejects multiple devices per VF, allocates a vDPA object, validates requested features and queue-pair count, resets and initializes firmware, selects MAC address, maps notify areas, initializes queue entries, registers for PDS reset/link events, registers the vDPA device, and creates debugfs files. Queue ready transitions call adminq VQ init/reset commands. Status changes allocate IRQs on DRIVER_OK, reset firmware and callbacks on status zero, map notifications on FEATURES_OK, and release IRQs when DRIVER_OK is cleared. Device delete unregisters events and vDPA device, resets hardware, and resets debugfs.

## Dependencies
The file depends on vDPA core APIs, virtio-net/virtio PCI modern helpers, PDS adminq commands from `cmds.c`, PDS auxiliary state, PDS notification registration, PCI MSI-X, and debugfs helpers.

## Integration Points
Netlink vDPA management calls enter through `dev_add`/`dev_del` installed by `pds_vdpa_get_mgmt_info`. The vDPA bus calls `pds_vdpa_ops` for queue/config/status operations. Adminq commands are the firmware boundary, while `vp_modern_*` handles virtio PCI config and notify mapping.

## Risks
Queue state get/set is denied while a VQ is enabled. Packed-ring index inversion must match firmware encoding. The driver advertises `VIRTIO_NET_F_MAC` even if hardware lacks it and strips the bit before writing features to hardware, so MAC emulation behavior is intentional but subtle. IRQ allocation requests one MSI-X vector per supported VQ.

## Test/Build Signals
Useful signals include successful management-device registration, `vdpa dev add` creating one device, debugfs config/VQ files, adminq init/reset success, MSI-X allocation success, and vendor event callbacks on PDS reset/link changes.
