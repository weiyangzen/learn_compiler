# Research: sources/linux/drivers/net/mdio/mdio-bcm-unimac.c

## Purpose
Provides the Broadcom UniMAC MDIO controller driver used by GENET MACs and Broadcom switches.

## Important APIs/Data Structures
`struct unimac_mdio_priv` holds the bus, MMIO base, wait callback, clock, and requested MDIO clock frequency. It installs C22 read/write callbacks plus `unimac_mdio_reset` as a PHY discovery workaround.

## Control Flow
Probe maps the integrated register resource, reads optional `clock-frequency`, handles platform data or default polling mode, obtains an optional clock, configures callbacks, programs the divider, and registers OF PHYs. Each read/write enables the clock, writes `MDIO_CMD`, starts the transaction, waits, checks read-fail unless TA is ignored, and disables the clock. Reset performs dummy BMSR reads on candidate PHY addresses to work around first-access failures on some integrated PHYs.

## Dependencies
Depends on OF MDIO, optional platform data, optional clocks, endian-aware MMIO access, PHYLIB, and PM resume hooks.

## Integration Points
Matched by many Broadcom compatible strings including `brcm,genet-mdio-*` and `brcm,unimac-mdio`. Platform data can supply a custom wait function and PHY mask.

## Risks
Clock divider requests can be ignored if out of range. The dummy-read reset depends on correct PHY masks or DT child addresses. Broken turnaround handling relies on `phy_ignore_ta_mask`. Big-endian MIPS uses raw accessors.

## Test/Build Signals
Build under `CONFIG_MDIO_BCM_UNIMAC`. Runtime signals include PHY discovery after dummy reads, valid clock-frequency programming, successful resume reconfiguration, and expected behavior with `broken-turn-around` PHYs.
