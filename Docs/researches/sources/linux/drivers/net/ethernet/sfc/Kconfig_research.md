# Research: sources/linux/drivers/net/ethernet/sfc/Kconfig

## Purpose
- Defines Kconfig options for Solarflare/Xilinx SFC Ethernet drivers and related optional features.
- Provides the vendor menu gate, main SFC driver option, MTD/hwmon/SR-IOV/MCDI logging feature toggles, and sources subdriver Kconfigs for Falcon and Siena.

## Important APIs/Data Structures
- `config NET_VENDOR_SOLARFLARE` is the vendor menu gate and defaults to enabled.
- `config SFC` is the main SFC9100/EF100-family tristate driver option; it depends on PCI and optional PTP clock support and selects MDIO, CRC32, and NET_DEVLINK.
- `config SFC_MTD` exposes onboard flash/EEPROM through MTD when SFC and compatible MTD linkage are available.
- `config SFC_MCDI_MON` enables firmware-managed sensor exposure through hwmon when linkage permits it.
- `config SFC_SRIOV` enables SR-IOV support and depends on SFC, PCI_IOV, and INET.
- `config SFC_MCDI_LOGGING` enables MCDI command/response tracing support.

## Control Flow
- If `NET_VENDOR_SOLARFLARE` is disabled, all SFC options and sourced subdriver Kconfigs are hidden.
- Selecting `SFC` determines whether the top-level `sfc.o` composite driver is built.
- Optional booleans add extra objects to `sfc.o` through the Makefile.
- The file sources `drivers/net/ethernet/sfc/falcon/Kconfig` and `drivers/net/ethernet/sfc/siena/Kconfig` under the same vendor gate.

## Dependencies
- Depends on Linux Kconfig symbols for PCI, PTP, MTD, HWMON, PCI_IOV, INET, MDIO, CRC32, and NET_DEVLINK.
- Paired with the SFC Makefile for object selection.
- Describes driver families whose implementation files are mostly outside this work item.

## Integration Points
- `CONFIG_SFC` controls the top-level Solarflare/Xilinx SFC driver.
- `CONFIG_SFC_MTD`, `CONFIG_SFC_MCDI_MON`, `CONFIG_SFC_SRIOV`, and `CONFIG_SFC_MCDI_LOGGING` control feature compilation and runtime support in companion source files.
- Sourced Falcon and Siena Kconfig files integrate older subfamilies into the same vendor menu.

## Risks
- Linkage constraints such as `!(SFC=y && MTD=m)` and `!(SFC=y && HWMON=m)` are necessary; relaxing them can create built-in/module dependency failures.
- Feature defaults are mostly enabled, so enabling `SFC` can pull in extra code paths unless dependencies are absent.
- Help text must stay aligned with hardware support as SFC9100 and EF100 families evolve.

## Test/Build Signals
- Kconfig should auto-select MDIO, CRC32, and NET_DEVLINK when `SFC` is enabled.
- With `CONFIG_SFC=m`, the expected module name is `sfc`.
- Optional feature selections should add corresponding objects in the Makefile without unresolved symbols.
