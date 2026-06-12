# Research: sources/linux/drivers/net/ethernet/oki-semi/pch_gbe/pch_gbe_phy.c

## Purpose
`pch_gbe_phy.c` implements PHY access and PHY-specific initialization for the PCH Gigabit Ethernet driver. It wraps MAC MIIM register transactions, discovers PHY identity, resets and powers the PHY, programs RGMII behavior, configures default advertisement/control registers, and handles AR8031-specific delay and hibernation quirks.

## Important APIs/Data Structures
The file defines PHY register addresses, MII control/status bit masks, default register values, Atheros/Qualcomm AR803x identifiers, debug register offsets, and hibernation/TX-clock-delay bits. Public functions include `pch_gbe_phy_get_id`, `pch_gbe_phy_read_reg_miic`, `pch_gbe_phy_write_reg_miic`, `pch_gbe_phy_hw_reset`, `pch_gbe_phy_power_up`, `pch_gbe_phy_power_down`, `pch_gbe_phy_set_rgmii`, `pch_gbe_phy_init_setting`, and `pch_gbe_phy_disable_hibernate`.

## Control Flow
Register reads and writes check register range and call `pch_gbe_mac_ctrl_miim` with read or write direction. PHY ID retrieval reads `PHY_ID1` and `PHY_ID2`, extracts revision from the second word, and records ID/revision in `hw->phy`. Software reset sets the MII reset bit. Hardware reset toggles the MAC reset path and waits the configured delay. Power up/down clear or set the MII power-down bit. RGMII mode and initialization write PHY-specific control, autonegotiation, next-page, 1000T, LED, and control defaults. AR8031 helper paths program debug registers for TX clock delay and hibernation disable when platform data requests them.

## Dependencies
The file depends on `pch_gbe.h`, `pch_gbe_phy.h`, MII register conventions, MIIM access provided by `pch_gbe_main.c`, timing helpers such as `udelay`/sleep delays, and adapter platform data for optional PHY quirks.

## Integration Points
`pch_gbe_main.c` calls these helpers during probe, open, stop, suspend/resume, remove, and platform-specific initialization. Ettool register dumping uses `PCH_GBE_PHY_REGS_LEN` from the PHY header and reads PHY registers through the same MIIM mechanism.

## Risks
`pch_gbe_mac_ctrl_miim` returns `0` on timeout with no separate error channel, so read callers cannot always distinguish timeout from a legitimate zero value. PHY-specific defaults can disrupt non-AR803x PHYs if applied too broadly. Debug-register programming for AR8031 must preserve unrelated bits. Power and reset sequencing is hardware-sensitive and tied to platform data flags.

## Test/Build Signals
Build signals include successful linking against `pch_gbe_mac_ctrl_miim` and shared hardware structures. Runtime signals include PHY ID discovery, valid link negotiation, correct RGMII speed behavior at 10/100/1000 Mbps, suspend/resume PHY power transitions, AR8031 TX clock delay behavior on MinnowBoard-class hardware, and successful hibernation disable when requested.
