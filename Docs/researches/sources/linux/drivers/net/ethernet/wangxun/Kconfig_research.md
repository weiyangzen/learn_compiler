# Research: sources/linux/drivers/net/ethernet/wangxun/Kconfig

## Purpose
This Kconfig fragment exposes Wangxun Ethernet driver support, the shared `LIBWX` library, physical-function drivers for GbE and 10/25/40GbE adapters, and virtual-function drivers.

## Important APIs/Data Structures
`NET_VENDOR_WANGXUN` gates the menu and defaults to `y`. `LIBWX` is a tristate common library selected by all Wangxun drivers and depends on `PTP_1588_CLOCK_OPTIONAL`; it selects `PAGE_POOL`, `DIMLIB`, and `PHYLINK`. `NGBE`, `TXGBE`, `TXGBEVF`, and `NGBEVF` are driver options selecting `LIBWX` with additional dependencies and helper selections.

## Control Flow
Configuration flow is declarative. Enabling a PF or VF driver selects the shared library. `TXGBE` additionally pulls in PHY, regmap, SFP, GPIO, PCS, I2C, clock, and optional HWMON support. VF drivers require MSI/MSI-X-related PCI support through `PCI_MSI`.

## Dependencies
All Wangxun drivers depend on `PTP_1588_CLOCK_OPTIONAL` either directly or through `LIBWX`. PF drivers depend on `PCI`; VFs depend on `PCI_MSI`. `TXGBE` has the broadest dependency set: `COMMON_CLK`, `I2C_DESIGNWARE_PLATFORM`, Marvell 10G PHY, SFP, GPIO IRQ chip, XPCS, and related infrastructure.

## Integration Points
The symbols are consumed by `sources/linux/drivers/net/ethernet/wangxun/Makefile` and `libwx/Makefile`. Documentation paths in help text point to Wangxun driver docs for `ngbe`, `txgbe`, and VF variants. The shared library is the common integration layer for hardware, ethtool, PTP, mailbox, SR-IOV, and VF support.

## Risks
Because `LIBWX` is selected rather than directly prompted, dependency mistakes in a selecting driver can surface as unmet dependency warnings. `TXGBE` selects many subsystems, increasing the chance of configuration interactions. VF help text explicitly notes MSI-X support is required for correct operation, so configurations lacking usable MSI-X may build but not function.

## Test/Build Signals
Config tests should verify each Wangxun driver selects `LIBWX` and that `TXGBE` selects its additional dependencies. Build tests should cover `NGBE`, `TXGBE`, `TXGBEVF`, and `NGBEVF` as modules and built-in where dependency constraints allow, with `LIBWX` built once and shared.
