# Research: sources/linux/drivers/net/ethernet/apm/xgene-v2/mac.c

## Purpose
- This file implements the v2 RGMII MAC programming routines: reset, speed-dependent mode setup, station address programming, and TX/RX enable/disable.
- It is the MAC-side hardware partner to the v2 MDIO and netdev lifecycle code.

## Important APIs/Data Structures
- `xge_mac_reset()` toggles `MAC_CONFIG_1` soft reset.
- `xge_mac_set_speed()` updates MAC, interface-control, RGMII, ICM, and ECM registers according to `pdata->phy_speed`.
- `xge_mac_set_station_addr()`, `xge_mac_init()`, `xge_mac_enable()`, and `xge_mac_disable()` program address and traffic enable state.

## Control Flow
- `xge_port_init()` calls `xge_mac_init()` during hardware initialization.
- `xge_adjust_link()` in `mdio.c` updates `pdata->phy_speed`, calls `xge_mac_set_speed()`, and enables or disables the MAC as link changes.
- `xge_open()`, `xge_close()`, `xge_timeout()`, and MAC address changes in `main.c` call the MAC helpers to coordinate runtime state.

## Dependencies
- Depends on `main.h`, MAC register definitions from `mac.h`, and CSR helpers from `enet.c`.
- Uses Linux PHY speed constants such as `SPEED_10`, `SPEED_100`, and `SPEED_1000`.

## Integration Points
- Integrates PHY link negotiation with MAC register state through `pdata->phy_speed`.
- Shares the netdev MAC address from `pdata->ndev->dev_addr` with hardware station address registers.
- Coordinates with descriptor/NAPI start-stop paths in `main.c` so TX/RX are enabled only around active netdev operation.

## Risks
- The bit helper in `mac.h` uses masks based on position and length; field definition mistakes would silently misprogram speed or interface mode.
- The default branch in speed selection treats unknown speeds like gigabit mode, so callers must keep `phy_speed` accurate.
- `xge_mac_enable()` reads back `MAC_CONFIG_1` into a local variable without using it, which is harmless but suggests a possible intended posted-write flush.

## Test/Build Signals
- Runtime signal is PHY status changes causing MAC speed reprogramming and successful traffic at 10/100/1000 RGMII modes.
- Build signal is resolution of all MAC helpers listed in `mac.h` by this translation unit.
