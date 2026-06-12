# Research: sources/linux/include/uapi/linux/vfio_zdev.h

## Purpose

`vfio_zdev.h` defines VFIO device-info capability payloads for s390 zPCI devices. It extends the generic VFIO capability chain with zPCI-specific function, group, utility string, and function path metadata.

## Important APIs/Data Structures

- `struct vfio_device_info_cap_zpci_base` reports DMA address range, physical channel ID, virtual function number, measurement block length, PCI function type/group, and PCI function handle.
- `struct vfio_device_info_cap_zpci_group` reports group-level DMA mask, MSI address, flags, measurement update interval, MSI count, store block limits, PCI version, and interpreted store block limit.
- `VFIO_DEVICE_INFO_ZPCI_FLAG_REFRESH` marks program-specified TLB refresh support in group flags.
- `struct vfio_device_info_cap_zpci_util` carries a variable-length EBCDIC utility string.
- `struct vfio_device_info_cap_zpci_pfip` carries a variable-length PCI function path string.

## Control Flow

The data is returned through the generic `VFIO_DEVICE_GET_INFO` capability chain. Userspace first checks `VFIO_DEVICE_FLAGS_CAPS`, follows `cap_offset`, then interprets capability IDs declared in `vfio.h` as the zPCI-specific structures in this header. Version comments indicate fields added after version 1.

## Dependencies

The header includes `<linux/types.h>` and `<linux/vfio.h>`. It depends on `struct vfio_info_cap_header` and zPCI capability IDs from the base VFIO UAPI.

## Integration Points

- Integrates directly with `vfio.h` capability IDs `VFIO_DEVICE_INFO_CAP_ZPCI_BASE`, `GROUP`, `UTIL`, and `PFIP`.
- Used by s390 VFIO zPCI device userspace to configure DMA windows, MSI routing, measurement behavior, and device identity.
- Variable-length strings integrate with capability-chain buffer sizing: callers must provide a large enough info buffer to read full payloads.

## Risks

Capability chains require offset-based parsing and correct `argsz` handling. The utility string is documented as EBCDIC, so consumers must not treat it as UTF-8 without conversion. Versioned structs add fields over time; old userspace must honor `argsz` and capability versions, while new userspace must handle shorter payloads.

## Test/Build Signals

Build validation should confirm inclusion with `vfio.h` and stable structure layout. Runtime tests should query `VFIO_DEVICE_GET_INFO` for zPCI devices with too-small and full buffers, parse all advertised zPCI capabilities, verify variable-length string sizes, and check behavior when newer version fields are absent.
