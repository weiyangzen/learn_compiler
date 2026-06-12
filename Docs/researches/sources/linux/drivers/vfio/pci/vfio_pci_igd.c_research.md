# Research: sources/linux/drivers/vfio/pci/vfio_pci_igd.c

## Purpose

This file adds Intel integrated graphics device-specific VFIO regions. It exposes the IGD OpRegion as a read-only region, optionally appends an extended VBT, virtualizes the OpRegion PCI config pointer, and exposes read-only host-bridge and LPC-bridge config regions needed by IGD guest drivers.

## Important APIs and Data Structures

- `struct igd_opregion_vbt` stores the mapped OpRegion and optional extended VBT mapping.
- `vfio_pci_igd_init()` initializes all IGD-specific regions.
- `vfio_pci_is_intel_display()` identifies Intel display devices.
- `vfio_pci_igd_opregion_init()` validates and registers the OpRegion region.
- `vfio_pci_igd_cfg_init()` registers host and LPC bridge config regions.
- `vfio_pci_igd_rw()` serves read-only OpRegion/VBT data with version and RVDA patching.
- `vfio_pci_igd_cfg_rw()` serves read-only config-space bytes from the host or LPC bridge.

## Control Flow

OpRegion initialization reads config offset `0xfc`, rejects null or all-ones addresses, maps 8 KiB, verifies the `IntelGraphicsMem` signature, reads the OpRegion size, and checks the version. For OpRegion 2.0 or later, it reads RVDA/RVDS and maps the extended VBT when both are present. Version 2.0 absolute RVDA is normalized to a contiguous VFIO-visible layout by patching reads so userspace sees a 2.1-style relative VBT at offset 8 KiB.

After registration, the OpRegion address is stored in `vconfig` and the corresponding config bytes are marked `PCI_CAP_ID_INVALID_VIRT`, preventing userspace writes to the real register. Config-region initialization locates domain 0 bus 0 device 0 function 0 as the Intel host bridge and device 0x1f function 0 as the Intel LPC bridge, then registers read-only device-specific regions for each.

Region read paths reject writes and out-of-range offsets. The OpRegion path copies around patched fields in chunks, while the bridge config path performs aligned PCI config reads and copies little-endian values to userspace.

## Dependencies

This file depends on PCI config access, `memremap()`/`memunmap()`, VFIO region registration, and private config-map constants from `vfio_pci_priv.h`. It assumes Intel IGD firmware OpRegion layout and legacy host/LPC bridge locations on domain 0.

## Integration Points

- `vfio_pci_priv.h` exposes IGD helpers when `CONFIG_VFIO_PCI_IGD` is enabled.
- A VFIO PCI variant can call `vfio_pci_igd_init()` after config emulation has allocated `vconfig` and `pci_config_map`.
- Registered regions are reported by `vfio_pci_ioctl_get_region_info()` as device-specific regions.
- Region release is called from `vfio_pci_core_disable()` when device-specific regions are torn down.

## Risks

The file maps firmware-provided physical addresses, so signature and size validation are critical. Error unwinding around multiple region registrations is delicate: once the first region is registered, later failures rely on core region release during device teardown. Domain 0 host/LPC bridge assumptions may not fit every platform or virtual topology. OpRegion 2.0 VBT normalization must preserve byte-exact reads across arbitrary offsets and counts.

## Test and Build Signals

Build with `CONFIG_VFIO_PCI_IGD`. Runtime signals include Intel display detection, successful OpRegion region discovery, read-only rejection for writes, patched OpRegion version/RVDA when an extended VBT exists, host/LPC config region availability on supported systems, and clean memunmap/pci_dev_put behavior on VFIO close.
