# Research: sources/linux/drivers/net/dsa/realtek/rtl83xx.c

## Purpose
This file is the common support layer for Realtek DSA switches in the RTL83xx-style driver family. It owns common regmap locking, user MDIO bus registration for integrated PHYs, common probe allocation, DSA switch registration/unregistration, shutdown handling, and reset GPIO/reset-controller helpers.

## Important APIs/Data Structures
`struct realtek_interface_info` supplies management-transport-specific register read/write hooks. `rtl83xx_probe()` allocates `struct realtek_priv` plus chip-private storage, initializes locked and no-lock regmaps, stores the selected `realtek_variant`, parses reset and LED-disable properties, and performs optional external reset. Exported functions include `rtl83xx_lock()`, `rtl83xx_unlock()`, `rtl83xx_setup_user_mdio()`, `rtl83xx_register_switch()`, `rtl83xx_unregister_switch()`, `rtl83xx_shutdown()`, `rtl83xx_remove()`, `rtl83xx_reset_assert()`, and `rtl83xx_reset_deassert()`.

## Control Flow
Bus-specific Realtek probe code calls `rtl83xx_probe()` with SMI or MDIO register operations. The common probe builds regmaps around those callbacks, stores driver data, and optionally toggles reset lines. Later, `rtl83xx_register_switch()` calls the chip variant's `detect()` callback, fills the embedded `dsa_switch`, and registers it with DSA. Chip setup can call `rtl83xx_setup_user_mdio()` to expose integrated PHYs through an OF `mdio` child. Remove and shutdown paths unregister or shut down the DSA switch.

## Dependencies
This file depends on `realtek.h` for `realtek_priv` and variant definitions, `rtl83xx.h` for declarations, Linux regmap, OF MDIO, reset-controller and GPIO support through fields in `realtek_priv`, and DSA registration APIs. It exports symbols in the `REALTEK_DSA` namespace for chip drivers.

## Integration Points
`realtek-smi` and `realtek-mdio` transport drivers use this file as their common backend. Chip-specific drivers such as `rtl8365mb.c` and `rtl8366rb.c` depend on the common regmap layout, `map_nolock` plus explicit locking for PHY sequences, reset helpers, and user MDIO bus registration. DSA integration is standardized by copying variant `ds_ops` and `phylink_mac_ops` into the switch.

## Risks
The no-lock regmap is safe only when callers manually hold `priv->map_lock`; chip-specific multi-register sequences must be disciplined. Register formatting is fixed at 10 register bits and 16 value bits with big-endian register formatting, so variants with different management formats need a different common path. `rtl83xx_remove()` is currently a placeholder, relying on devres and DSA unregister for cleanup. Missing `mdio` child nodes prevent integrated PHY bus setup.

## Test/Build Signals
Build signals include successful namespace exports and compilation by both SMI and MDIO Realtek variants. Runtime validation should confirm regmap creation, optional reset sequencing, chip detect callback execution, DSA switch registration, user MDIO bus registration from device tree, and clean shutdown/remove without double-unregistering after shutdown.
