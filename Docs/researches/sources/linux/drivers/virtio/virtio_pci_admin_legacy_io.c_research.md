# Research: sources/linux/drivers/virtio/virtio_pci_admin_legacy_io.c

## Purpose
This file exports helper APIs that let VF-oriented callers access legacy virtio PCI common/device configuration and notification information through the PF modern admin virtqueue. It is a bridge for legacy IO emulation over the virtio PCI admin command mechanism.

## Important APIs and Data Structures
The exported APIs are `virtio_pci_admin_has_legacy_io()`, `virtio_pci_admin_legacy_common_io_write()`, `virtio_pci_admin_legacy_device_io_write()`, `virtio_pci_admin_legacy_common_io_read()`, `virtio_pci_admin_legacy_device_io_read()`, and `virtio_pci_admin_legacy_io_notify_info()`. The helpers build `struct virtio_admin_cmd` objects with `struct scatterlist` payloads/results using legacy read/write/notify structs from `<linux/virtio_pci_admin.h>`.

## Control Flow
Each operation starts from a VF `pci_dev`, obtains the PF virtio device via `virtio_pci_vf_get_pf_dev()`, verifies the VF ID with `pci_iov_vf_id()`, fills an admin command for `VIRTIO_ADMIN_GROUP_TYPE_SRIOV` and `group_member_id = vf_id + 1`, and submits it through `vp_modern_admin_cmd_exec()`. Writes allocate a payload containing offset plus registers. Reads allocate a request payload and use the caller buffer as result scatterlist. Notify-info fetches a table of notify entries and scans for matching BAR flags before returning BAR number and offset.

## Dependencies
The file depends on the virtio PCI common PF lookup helper, the modern admin command executor, SR-IOV VF numbering, scatterlist helpers, GFP allocations, and admin command definitions for legacy common/device config and notify info.

## Integration Points
The exported symbols are intended for other virtio PCI or VF management code that needs legacy-compatible access for SR-IOV member devices. Capability checking is tied to the PF's negotiated `VIRTIO_F_ADMIN_VQ` feature and `admin_vq.supported_cmds` bitmap populated by `virtio_pci_modern.c`.

## Risks
Callers must serialize access for a given member device as documented by the helper comments. The helpers assume the PF driver is bound and has initialized admin queue command support; otherwise they fail with `-ENODEV` or `-EOPNOTSUPP` from the lower layer. Notify-info can legitimately return `-ENOENT` when no entry matches the requested flags. Input offset/size validation is delegated to the device/admin command semantics, so misuse can surface as admin command errors.

## Test and Build Signals
Build coverage requires `CONFIG_VIRTIO_PCI_ADMIN_LEGACY` and admin command definitions. Runtime signals include `virtio_pci_admin_has_legacy_io()` returning true only after PF admin queue negotiation, successful read/write round trips to VF legacy config space, notify BAR lookup returning expected BAR/offset pairs, and clean negative errors for unbound PFs, invalid VF IDs, unsupported commands, or missing notify entries.
