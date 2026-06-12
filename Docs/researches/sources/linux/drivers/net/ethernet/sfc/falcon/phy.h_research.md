# Research: sources/linux/drivers/net/ethernet/sfc/falcon/phy.h

## Purpose
This header collects Falcon PHY operation exports and small PHY-specific control constants. It links board/NIC code to the supported PHY implementations and exposes LED/GPIO controls for those PHYs.

## Important APIs/Data Structures
The header declares operation tables `falcon_sfx7101_phy_ops`, `falcon_qt202x_phy_ops`, and `falcon_txc_phy_ops`. It declares `tenxpress_set_id_led()`, `falcon_qt202x_set_led()`, `falcon_txc_set_gpio_dir()`, and `falcon_txc_set_gpio_val()`. Quake LED constants include `QUAKE_LED_LINK_INVAL`, `QUAKE_LED_LINK_STAT`, `QUAKE_LED_LINK_ACT`, `QUAKE_LED_LINK_ACTSTAT`, `QUAKE_LED_OFF`, `QUAKE_LED_ON`, `QUAKE_LED_LINK_INPUT`, `QUAKE_LED_TXLINK`, and `QUAKE_LED_RXLINK`. TXC GPIO direction constants are `TXC_GPIO_DIR_INPUT` and `TXC_GPIO_DIR_OUTPUT`.

## Control Flow
This header has no runtime control flow. Consumers select a `struct ef4_phy_operations` table based on PHY type and call the corresponding function pointers. LED and GPIO callers use the declared helper functions implemented by individual PHY source files.

## Dependencies
The header depends on `struct ef4_phy_operations`, `struct ef4_nic`, and `enum ef4_led_mode` from the shared driver headers included by consumers. The QT202x LED values correspond to Quake-specific MDIO LED register behavior used by `qt202x_phy.c`.

## Integration Points
Board probing and NIC port probing use the exported PHY operation tables to attach PHY behavior to `efx->phy_op`. Identification LED handling uses Tenxpress or QT202x helpers. TXC GPIO helpers support board-level wiring and PHY control for TXC43128-style devices.

## Risks
Because this is a cross-PHY declaration point, stale prototypes or missing operation table definitions break multiple board configurations. LED mode constants are hardware-specific and can produce wrong visual behavior if reused for a different PHY. Callers must ensure the selected helper matches the actual `phy_type`.

## Test/Build Signals
Successful builds verify that the referenced PHY operation tables and helper functions are defined when their PHY files are compiled. Runtime signals include correct PHY probe selection, link initialization, identification LED behavior, QT202x LED mode changes, and TXC GPIO side effects on supported boards.
