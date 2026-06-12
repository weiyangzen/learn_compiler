# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/Kconfig

## Purpose
This Kconfig file defines the Synopsys/STMMAC Ethernet core, optional self-tests, platform glue drivers, PCI support, and many SoC-specific DWMAC integration drivers.

## Important APIs/Data Structures
The root symbol is `STMMAC_ETH`, a tristate that selects core dependencies such as PHYLINK, PCS helpers, page-pool, MII, CRC32, and PTP clock support. Major child symbols include `STMMAC_SELFTESTS`, `STMMAC_PLATFORM`, `STMMAC_LIBPCI`, `STMMAC_PCI`, and glue symbols such as `DWMAC_DWC_QOS_ETH`, `DWMAC_GENERIC`, `DWMAC_ANARION`, `DWMAC_EIC7700`, `DWMAC_INGENIC`, `DWMAC_IMX8`, `DWMAC_INTEL_PLAT`, and `DWMAC_INTEL`.

## Control Flow
Selecting `STMMAC_ETH` exposes platform and PCI choices. Platform glue symbols generally depend on `STMMAC_PLATFORM`, `OF`, and SoC-specific architecture or `COMPILE_TEST`. PCI symbols depend on `STMMAC_ETH`, `PCI`, and shared PCI helper support. Several glue options select helpers such as `MFD_SYSCON`, `REGMAP`, `DW_XPCS`, or `STMMAC_PCI`.

## Dependencies
The configuration graph encodes the driver stack: the common stmmac core, optional platform parser/probe layer, optional PCI wrapper, and per-SoC glue. It also depends on generic kernel networking, PHY, PTP, reset, clock, and DT subsystems as selected or implied by each glue option.

## Integration Points
The symbols in this file map directly to object rules in `stmmac/Makefile`. The listed source files in this work item are enabled by `DWMAC_ANARION`, `DWMAC_DWC_QOS_ETH`, `DWMAC_EIC7700`, `DWMAC_GENERIC`, `DWMAC_IMX8`, `DWMAC_INGENIC`, `DWMAC_INTEL_PLAT`, and `DWMAC_INTEL`.

## Risks
The file carries many architecture-specific dependency expressions; a missing `select` or dependency can produce build failures only under `COMPILE_TEST`. Glue drivers that call common platform helpers must depend on `STMMAC_PLATFORM`. PCI glue must align `STMMAC_LIBPCI`, `STMMAC_PCI`, and device-specific symbols. Defaults can cause broad build coverage, so stale object rules are quickly exposed.

## Test/Build Signals
Kconfig tests should exercise `STMMAC_ETH` built-in and module builds, platform-only builds, PCI-only builds, and `COMPILE_TEST` for each glue symbol. Build output should match `stmmac/Makefile` object names for every enabled symbol.
