# Research: sources/linux/drivers/net/ethernet/sfc/Makefile

## Purpose
- Defines the top-level Solarflare/Xilinx SFC driver object composition and subdirectory traversal for Falcon and Siena variants.

## Important APIs/Data Structures
- `sfc-y` lists the core objects linked into `sfc.o`, including netdev core, common channels, NIC support, EF10/EF100 support, TX/RX paths, selftest, ethtool, PTP, MCDI, filters, monitoring, devlink, and reflash support.
- `sfc-$(CONFIG_SFC_MTD)` conditionally adds `mtd.o`.
- `sfc-$(CONFIG_SFC_SRIOV)` conditionally adds SR-IOV, representor, MAE, and traffic-control related objects.
- `obj-$(CONFIG_SFC) += sfc.o` builds the composite driver.
- `obj-$(CONFIG_SFC_FALCON) += falcon/` and `obj-$(CONFIG_SFC_SIENA) += siena/` delegate older variant builds to subdirectories.

## Control Flow
- Kbuild combines `sfc-y` and enabled `sfc-*` conditional lists into the composite `sfc.o`.
- When the main SFC symbol is built-in or modular, `sfc.o` follows the same state.
- Falcon and Siena subdirectories are entered only when their Kconfig symbols are enabled.

## Dependencies
- Depends on `sources/linux/drivers/net/ethernet/sfc/Kconfig` for `CONFIG_SFC`, `CONFIG_SFC_MTD`, `CONFIG_SFC_SRIOV`, `CONFIG_SFC_FALCON`, and `CONFIG_SFC_SIENA`.
- References many SFC implementation files outside this work item, plus `bitfield.h` as a shared helper included by SFC sources.

## Integration Points
- The resulting `sfc.o` is the module/built-in unit for the main SFC9100/EF100-family driver.
- Optional SR-IOV selection integrates representor, MAE, TC binding, counter, encap-action, and conntrack implementation files into the same driver object.
- Falcon and Siena are kept as separate subdirectory builds rather than being linked into the top-level `sfc.o`.

## Risks
- Composite object ordering can matter for initialization and symbol resolution; adding files should follow existing grouping.
- `SFC_MCDI_MON` and `SFC_MCDI_LOGGING` are Kconfig options, but this Makefile always includes `mcdi_mon.o` and does not list a separate logging object, so feature gating must occur in source code or elsewhere.
- Conditional SR-IOV pulls in many advanced datapath files; missing dependencies in Kconfig would surface as compile or link failures here.

## Test/Build Signals
- With `CONFIG_SFC=y/m`, Kbuild should produce `sfc.o` from the listed core objects.
- With `CONFIG_SFC_MTD=y`, `mtd.o` should be included.
- With `CONFIG_SFC_SRIOV=y`, SR-IOV, representor, MAE, and TC-related objects should be included.
- With Falcon or Siena symbols enabled, Kbuild should descend into the respective subdirectories.
