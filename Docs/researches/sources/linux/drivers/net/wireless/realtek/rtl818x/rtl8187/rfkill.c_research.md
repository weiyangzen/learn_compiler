# Research: sources/linux/drivers/net/wireless/realtek/rtl818x/rtl8187/rfkill.c

## Purpose
This file implements hardware RF-kill polling for RTL8187 devices. It reads the wireless switch state from GPIO registers and reports that state to cfg80211/mac80211 through the wiphy RF-kill interface.

## Important APIs/Data Structures
The public functions are `rtl8187_rfkill_init()`, `rtl8187_rfkill_poll()`, and `rtl8187_rfkill_exit()`. The key private helper is `rtl8187_is_radio_enabled()`, which uses `priv->rfkill_mask` and `priv->rfkill_off`.

## Control Flow
Initialization reads the current GPIO switch state, stores it in `priv->rfkill_off`, logs whether the switch is on or off, sets the wiphy hardware RF-kill state, and starts wiphy polling. Polling locks `conf_mutex`, reads the GPIO state again, compares it with the stored state, logs transitions, updates wiphy RF-kill state, and unlocks. Exit stops wiphy polling.

## Dependencies
The file depends on Linux types, USB/mac80211 headers, `rtl8187.h`, and `rfkill.h`. It uses `rtl818x_ioread8()` and `rtl818x_iowrite8()` over `GPIO0` and `GPIO1`.

## Integration Points
`dev.c` installs `rtl8187_rfkill_poll()` in `ieee80211_ops`, calls init after hardware registration, and calls exit during disconnect. Probe chooses `priv->rfkill_mask` based on product ID and EEPROM GPIO selection.

## Risks
The helper briefly writes `GPIO0` with the mask bit cleared before reading `GPIO1`; wrong masks can invert or miss switch state. The variable name `rfkill_off` stores enabled state, so maintainers can misread logic. Polling depends on device register access being valid while the wiphy is active.

## Test/Build Signals
Build success verifies the RF-kill hooks against mac80211 APIs. Runtime logs show initial switch state and on/off transitions. Hardware testing should flip supported physical switches and confirm cfg80211 reports blocked/unblocked state correctly.
