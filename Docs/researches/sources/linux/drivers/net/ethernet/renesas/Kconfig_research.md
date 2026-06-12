# Research: sources/linux/drivers/net/ethernet/renesas/Kconfig

## Purpose
This Kconfig fragment defines the selectable Renesas Ethernet driver family and the individual build options for SuperH Ethernet, Ethernet AVB, R-Car Ethernet Switch, shared Gen4 gPTP, and Ethernet-TSN support.

## Important APIs and Data Structures
- `NET_VENDOR_RENESAS` gates visibility of all Renesas Ethernet options.
- `SH_ETH`, `RAVB`, `RENESAS_ETHER_SWITCH`, `RENESAS_GEN4_PTP`, and `RTSN` are the build symbols consumed by the local Makefile.
- Dependency expressions constrain platform and test builds, while `select` lines pull in required networking, PHY, checksum, reset, page-pool, and PTP infrastructure.

## Control Flow
Kconfig evaluation first presents `NET_VENDOR_RENESAS`. If enabled, the nested driver options become available. `RAVB` depends on Renesas architecture or compile testing and optional PTP clock support, while `RENESAS_ETHER_SWITCH` and `RTSN` require the PTP clock core and select the shared `RENESAS_GEN4_PTP` helper. `RENESAS_GEN4_PTP` is normally selected by dependent drivers and appears directly only for compile testing.

## Dependencies
The fragment depends on global kernel Kconfig symbols such as `ARCH_RENESAS`, `SUPERH`, `COMPILE_TEST`, `PTP_1588_CLOCK`, and `PTP_1588_CLOCK_OPTIONAL`. It selects common networking facilities including `CRC32`, `MII`, `MDIO_BITBANG`, `PHYLIB`, `PHYLINK`, `PAGE_POOL`, and `RESET_CONTROLLER` according to each driver's needs.

## Integration Points
The selected symbols are consumed by `sources/linux/drivers/net/ethernet/renesas/Makefile` to choose objects. The dependency graph also links R-Car Switch and RTSN builds to the shared Gen4 PTP implementation. User-visible prompts and help text are the integration point with kernel configuration tools.

## Risks
Because `select` bypasses dependency prompts, incorrect selections can produce build failures if an implied subsystem has hidden unmet dependencies. `RENESAS_GEN4_PTP` is both selectable under `COMPILE_TEST` and selected by other drivers, so changes to its dependencies can affect multiple modules. Weak or missing dependencies on platform-only resources may surface only during compile-test or module load.

## Test and Build Signals
Useful signals are successful Kconfig resolution for built-in and module builds of `RAVB`, `RENESAS_ETHER_SWITCH`, `RENESAS_GEN4_PTP`, and `RTSN`, plus `COMPILE_TEST` builds on non-Renesas architectures. Menuconfig should hide child prompts when `NET_VENDOR_RENESAS=n` and expose only compatible options when it is enabled.
