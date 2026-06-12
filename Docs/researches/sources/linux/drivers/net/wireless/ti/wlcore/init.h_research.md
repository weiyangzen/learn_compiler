# Research: sources/linux/drivers/net/wireless/ti/wlcore/init.h

## Purpose
`init.h` declares common wlcore initialization entry points for hardware bringup, template reservation, PTA/energy detection, chip-specific initialization, per-VIF setup, AP rate setup, AP template setup, and STA hardware initialization.

## Important APIs and Data Structures
- Declared global init helpers: `wl1271_hw_init_power_auth()`, `wl1271_init_templates_config()`, `wl1271_init_pta()`, `wl1271_init_energy_detection()`, `wl1271_chip_specific_init()`, and `wl1271_hw_init()`.
- Declared per-role/per-VIF helpers: `wl1271_init_vif_specific()`, `wl1271_init_ap_rates()`, `wl1271_ap_init_templates()`, and `wl1271_sta_hw_init()`.
- The header includes `wlcore.h`, which supplies `struct wl1271`, `struct wl12xx_vif`, and mac80211 VIF type visibility.

## Control Flow
This header has no executable flow. It exposes the initialization functions implemented in `init.c` and, for some declarations, chip-specific or other common files not included in this subset. Callers use these declarations during wlcore probe, firmware boot, and mac80211 VIF activation.

## Dependencies
The declarations depend on wlcore core types and mac80211 `struct ieee80211_vif`. Consumers include main wlcore lifecycle code, role/VIF setup code, and chip-specific initialization.

## Integration Points
`init.c` implements most of these declarations and uses command, ACX, TX, IO, and hardware-op layers. Main wlcore code calls them to sequence global firmware initialization and VIF-specific firmware state before traffic begins.

## Risks
Some prototypes, such as `wl1271_hw_init_power_auth()` and `wl1271_chip_specific_init()`, are not implemented in the researched `init.c`, so they must resolve from other files or build configurations. Signature drift between this header and implementations will break common wlcore builds.

## Test and Build Signals
Compilation across wlcore common and chip-specific objects is the primary signal. Runtime signals are successful hardware init and VIF activation paths that call these declared helpers without unresolved symbols or mismatched semantics.
