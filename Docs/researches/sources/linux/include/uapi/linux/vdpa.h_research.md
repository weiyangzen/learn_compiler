# Research: sources/linux/include/uapi/linux/vdpa.h

## Purpose
`vdpa.h` defines the generic netlink management interface for Linux vDPA devices. It names the generic netlink family and enumerates commands and attributes used to list management devices, create/delete vDPA devices, query device configuration, fetch queue statistics, and set device attributes.

## Important APIs/Data Structures
`VDPA_GENL_NAME` is `"vdpa"` and `VDPA_GENL_VERSION` is `0x1`. `enum vdpa_command` includes management-device and device operations such as `VDPA_CMD_MGMTDEV_GET`, `VDPA_CMD_DEV_NEW`, `VDPA_CMD_DEV_DEL`, `VDPA_CMD_DEV_GET`, `VDPA_CMD_DEV_CONFIG_GET`, `VDPA_CMD_DEV_VSTATS_GET`, and `VDPA_CMD_DEV_ATTR_SET`. `enum vdpa_attr` defines typed netlink attributes for management bus/device names, supported classes, device name/ID/vendor ID, virtqueue limits, network config such as MAC/status/max queue pairs/MTU, negotiated and supported virtio features, queue index, vendor attributes, provisioned features, and block-device configuration such as capacity, block size, segment limits, discard/write-zeroes limits, read-only state, and flush support.

## Control Flow
There is no in-header logic. Runtime control flow is netlink transaction based: userspace sends a `vdpa` generic netlink command with required attributes; the kernel validates attributes, creates or modifies a vDPA object, and returns attributes or dump responses for list/config/stat commands.

## Dependencies
The file has no include dependencies. It relies semantically on Linux generic netlink encoding and virtio/vDPA subsystem definitions that interpret device IDs, feature bits, queue indexes, and device-specific config attributes.

## Integration Points
This header integrates with vDPA management tools, kernel generic netlink family registration, vDPA bus devices, virtio network and block device configuration reporting, and vendor-specific attributes exposed through the vDPA management interface.

## Risks
Risks include mis-typing netlink attributes and assuming all attributes apply to every device class. Network and block config attributes share the same enum namespace but are device-type specific. Feature attributes are 64-bit values and must not be truncated. New attributes must be appended before `VDPA_ATTR_MAX` to preserve numeric stability.

## Test/Build Signals
Signals include compiling userspace netlink tools, `vdpa` family discovery, dump tests for management devices and devices, create/delete tests with valid and invalid attributes, and netlink policy tests that verify documented attribute widths.
