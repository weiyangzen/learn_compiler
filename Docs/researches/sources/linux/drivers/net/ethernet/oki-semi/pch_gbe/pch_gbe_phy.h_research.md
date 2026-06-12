# Research: sources/linux/drivers/net/ethernet/oki-semi/pch_gbe/pch_gbe_phy.h

## Purpose
`pch_gbe_phy.h` declares the PHY helper interface used by the PCH Gigabit Ethernet driver and defines shared PHY constants.

## Important APIs/Data Structures
The header defines `PCH_GBE_PHY_REGS_LEN` as 32 and `PCH_GBE_PHY_RESET_DELAY_US` as 10. It declares PHY lifecycle and configuration functions: hardware reset, power up/down, RGMII setup, default initialization, and hibernation disable.

## Control Flow
The header does not execute code. It lets `pch_gbe_main.c` and `pch_gbe_ethtool.c` call into `pch_gbe_phy.c` without exposing local PHY implementation details.

## Dependencies
The declarations depend on `struct pch_gbe_hw`, which is defined in `pch_gbe.h`; this header includes `pch_gbe.h` directly. The functions are implemented in `pch_gbe_phy.c` and linked through the local Makefile.

## Integration Points
Main driver paths use these declarations for probe, open, stop, suspend/resume, remove, and platform quirks. Ettool register dump sizing depends on `PCH_GBE_PHY_REGS_LEN`.

## Risks
Any signature change must be coordinated with both the implementation and all callers. Since the header includes the large shared driver header, include-order or circular dependency changes should be made cautiously.

## Test/Build Signals
The main signal is successful compilation of all PCH GbE objects with no conflicting prototypes. Runtime validation is covered by PHY reset, power, RGMII, and hibernation tests in the implementation report.
