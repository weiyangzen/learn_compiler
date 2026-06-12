# Research: sources/linux/drivers/net/ethernet/cavium/Kconfig

## Purpose
This Kconfig file defines the Cavium Ethernet driver configuration menu and the symbols that select Thunder, PTP, LiquidIO, and Octeon management Ethernet support.

## Important APIs/Data Structures
- `NET_VENDOR_CAVIUM` gates the whole Cavium Ethernet subtree.
- `THUNDER_NIC_PF`, `THUNDER_NIC_VF`, `THUNDER_NIC_BGX`, and `THUNDER_NIC_RGX` describe Thunder NIC and MAC function drivers.
- `CAVIUM_PTP` enables the PCI PTP clock coprocessor driver.
- `LIQUIDIO_CORE`, `LIQUIDIO`, and `LIQUIDIO_VF` split LiquidIO shared code, PF-facing module, and VF-facing module.
- `OCTEON_MGMT_ETHERNET` covers Octeon management-port Ethernet.

## Control Flow
There is no runtime control flow. The file controls build-time symbol availability, dependencies, selections, implied symbols, and module names.

## Dependencies
- Most PCI Cavium drivers depend on `64BIT` and `PCI`; `LIQUIDIO_VF` specifically requires `PCI_MSI`.
- PTP support is guarded by `PTP_1588_CLOCK` or `PTP_1588_CLOCK_OPTIONAL`.
- Thunder MAC drivers select PHY/MDIO support; LiquidIO selects `CRC32`, firmware loading, `LIQUIDIO_CORE`, and `NET_DEVLINK`.

## Integration Points
- The symbols are consumed by Makefiles in the same subtree to include `common/`, `thunder/`, `liquidio/`, and `octeon/` objects.
- `LIQUIDIO` and `LIQUIDIO_VF` define module-facing product boundaries: `liquidio` and `liquidio_vf`.
- `THUNDER_NIC_VF` can imply `CAVIUM_PTP`, giving NIC VF timestamp users access to the common PTP clock when available.

## Risks
- Optional PTP handling differs between `CAVIUM_PTP`, `LIQUIDIO`, and `LIQUIDIO_VF`; build coverage needs both enabled and disabled PTP clock configurations.
- `LIQUIDIO_CORE` is a hidden tristate selected by both PF and VF drivers, so object composition depends on select paths rather than direct user choice.
- Thunder and LiquidIO share the vendor menu but have distinct dependencies; broad `NET_VENDOR_CAVIUM` testing can miss per-driver dependency gaps.

## Test/Build Signals
- Useful build signals are `CONFIG_CAVIUM_PTP=m/y`, `CONFIG_LIQUIDIO=m/y`, `CONFIG_LIQUIDIO_VF=m/y`, and Thunder PF/VF/BGX/RGX combinations.
- Negative build coverage should verify that missing `64BIT`, `PCI`, `PCI_MSI`, or PTP symbols disables or narrows the relevant entries as intended.
