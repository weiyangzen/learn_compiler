# Research: sources/linux/drivers/net/pcs/pcs-xpcs-wx.c

## Purpose
This file provides WangXun TXGBE-specific XPCS PMA and mode-switching support for 10GBASE-R, SGMII, and 1000BASE-X operation.

## Important APIs/Data Structures
- `txgbe_xpcs_switch_mode()` is the public mode-switch callback used by the XPCS core.
- Internal PMA helpers program 10GBASE-R and 1G operating points.
- `txgbe_pcs_poll_power_up()` waits for PCS power-up state.
- `txgbe_pma_init_done()` triggers and polls PMA initialization.
- `txgbe_xpcs_mode_quirk()` detects reset-induced fallback to default 10GBASE-R mode.

## Control Flow
Mode switch ignores unsupported interfaces. If the requested interface is already active and the reset quirk is not detected, it returns without programming. Otherwise it waits for PCS power-up, sets PCS/PMA control registers for 10GBASE-R or 1G-class operation, applies a block of PMA tuning writes, and waits for PMA reset completion.

## Dependencies
It depends on internal XPCS register helpers and MDIO constants. It is linked into the `pcs_xpcs` composite module and called from `pcs-xpcs.c` when the PMA id matches `WX_TXGBE_XPCS_PMA_10G_ID`.

## Integration Points
The XPCS core delegates interface switching to this file from `xpcs_switch_interface_mode()`. The same core then continues phylink configuration for C37/10G modes.

## Risks
The PMA tuning values are hardware-specific and largely unchecked; most writes ignore individual return values except polling paths. Reset fallback detection relies on current PCS type and cached interface state.

## Test/Build Signals
Runtime signals include successful mode changes between 10GBASE-R and SGMII/1000BASE-X, recovery after LAN reset resets PCS mode, timeout reporting for power-up or PMA initialization, and link stability after phylink reconfiguration.
