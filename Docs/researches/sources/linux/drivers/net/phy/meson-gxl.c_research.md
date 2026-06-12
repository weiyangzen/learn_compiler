# Research: sources/linux/drivers/net/phy/meson-gxl.c

## Purpose

`meson-gxl.c` supports Amlogic Meson internal Ethernet PHYs. It provides a custom driver for the Meson GXL internal PHY and a closely related entry for the Meson G12A internal PHY that delegates most behavior to SMSC LAN87xx helpers.

## Important APIs/Data Structures

- `meson_gxl_open_banks()` and `meson_gxl_close_banks()` toggle `TSTCNTL_TEST_MODE` to expose internal analog/DSP, WOL, and BIST banks.
- `meson_gxl_read_reg()` and `meson_gxl_write_reg()` access banked internal registers using `TSTCNTL`, `TSTREAD1`, and `TSTWRITE`.
- `meson_gxl_config_init()` programs fractional PLL registers `FR_PLL_CONTROL`, `FR_PLL_DIV1`, and `FR_PLL_DIV0` in the BIST bank.
- `meson_gxl_read_status()` wraps autonegotiation status handling and restarts autoneg when LPA data appears corrupt.
- `meson_gxl_phy[]` registers two PHY drivers: "Meson GXL Internal PHY" and "Meson G12A Internal PHY".

## Control Flow

For the GXL PHY, phylib calls `meson_gxl_config_init()` after matching PHY ID `0x01814400`, then later calls `meson_gxl_read_status()` during state-machine polling or interrupt-driven status updates. The read-status path first checks whether autonegotiation is enabled and complete. If complete, it reads the WOL-bank LPI status, `MII_LPA`, and `MII_EXPANSION`; if the reserved LPI status bit is missing or an autoneg-capable link partner did not acknowledge, it calls `genphy_restart_aneg()` instead of trusting the status. Otherwise it falls through to `genphy_read_status()`. The G12A entry uses SMSC probe/init/tunable/status routines instead of this custom GXL status workaround.

## Dependencies

The file depends on phylib, MII register definitions, ethtool types, bitfield helpers, and SMSC PHY helpers from `linux/smscphy.h`. Interrupt configuration and handling use `smsc_phy_config_intr()` and `smsc_phy_handle_interrupt()`. Both PHY entries mark MMD access unsupported through `genphy_read_mmd_unsupported()` and `genphy_write_mmd_unsupported()`.

## Integration Points

The MDIO table uses vendor matches for `0x01814400` and `0x01803301`. Both drivers set `PHY_IS_INTERNAL`, integrating them as SoC-internal PHYs rather than external transceivers. The GXL entry integrates custom banked-register and autoneg-recovery logic with generic PHY reset, suspend, and resume callbacks. The G12A entry integrates with the SMSC LAN87xx stack for initialization, link status, interrupts, and tunables.

## Risks

Bank access must always be closed after reads and writes; this file does that through the `out` path, but future edits must preserve it on all errors. The GXL autoneg corruption heuristic relies on a WOL-bank reserved bit and LPA/expansion interpretation; changing it can create restart loops or allow stale LPA data to reach phylib. PLL initialization values are fixed magic constants and should be treated as hardware tuning. The G12A driver entry depends on SMSC helper behavior, so changes to shared SMSC code can affect this file's runtime behavior.

## Test/Build Signals

Build signals include successful compilation with SMSC PHY helper declarations available. Runtime signals include successful bank open/read/write cycles, stable PLL initialization, correct interrupt operation through SMSC handlers, and successful recovery from known GXL autonegotiation failures without excessive restart loops. Link tests should cover autonegotiating and non-autonegotiating link partners because the status workaround specifically inspects both `MII_LPA` and `MII_EXPANSION`.
