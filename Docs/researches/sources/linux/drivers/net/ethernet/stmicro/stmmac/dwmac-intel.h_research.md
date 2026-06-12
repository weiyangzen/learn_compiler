# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac-intel.h

## Purpose
This header defines Intel mGBE SerDes, PTP clock, cross-timestamp, PMC/FIA, and MODPHY register constants used by the Intel PCI DWMAC glue driver.

## Important APIs/Data Structures
The file provides MDIO SerDes register addresses (`SERDES_GCR`, `SERDES_GSR0`, `SERDES_GCR0`), SerDes control/status masks, Intel MDIO addresses for adhoc and XPCS devices, ART and PTP clock selection constants, FIA lane register indexes, MODPHY register indexes, and 1G/2.5G MODPHY programming values.

## Control Flow
There is no executable control flow. `dwmac-intel.c` consumes these constants to poll SerDes status, transition power states, choose SGMII/2500BASE-X rates, program PMC IPC register tables, configure PTP clock muxes, and adjust cross timestamps.

## Dependencies
The header expects bit macros and DWMAC4 GPIO constants to be available through includers. It is private to Intel DWMAC support.

## Integration Points
`dwmac-intel.c` includes this file directly. The constants are used in MDIO transactions, PMC IPC writes, PTP GPIO status writes, and platform-specific setup for EHL/PSE/TGL/ADLN devices.

## Risks
These values are firmware/hardware contracts. The macro `SERSED_LINK_MODE_1G` appears misspelled and is not used by the current source. Wrong MODPHY constants can break SerDes link training. PTP clock mask differences between PSE and PCH must remain aligned with `intel_mgbe_ptp_clk_freq_config`.

## Test/Build Signals
Compile coverage comes from `CONFIG_DWMAC_INTEL`. Runtime validation should check SerDes P0/P3 transitions, 1G and 2.5G link-mode programming, PMC IPC writes to expected indexes, and PTP clock frequency selection on PSE and PCH variants.
