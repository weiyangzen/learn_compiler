# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/dm.h

## Purpose
This header defines RTL8723AE dynamic-management constants, enums, helper macros, and public function prototypes for DIG, dynamic TX power, RF saving, rate adaptation, and Bluetooth coexistence scheduling.

## Important APIs/Data Structures
- Thresholds include false-alarm DIG limits, near-field TX-power thresholds, bandwidth autoswitch thresholds, and rate-adaptive state ids.
- Enums define DIG operations, CCA modes, RF-saving states, and software antenna switch identifiers.
- `struct swat_t` stores software antenna switch trial state.
- `GET_UNDECORATED_AVERAGE_RSSI` selects RSSI source based on adhoc versus infrastructure mode.
- Public prototypes expose DM initialization, watchdog, DIG writes, TX-power tracking, rate mask init, RF saving, and BT coexistence.

## Control Flow
No runtime control flow is implemented here. The constants and prototypes shape the state machines implemented in `dm.c` and referenced by coexistence code.

## Dependencies
It requires kernel bit macros and rtlwifi/mac80211 mode constants through including translation units. Function prototypes depend on `struct ieee80211_hw`.

## Integration Points
`dm.c` consumes almost every definition. Bluetooth coexistence code calls `rtl8723e_dm_bt_get_rx_ss` indirectly through `hal_bt_coexist.c` and relies on the RSSI macro. The chip HAL operations call the public DM APIs.

## Risks
Threshold changes directly affect RF sensitivity, TX power, and coexistence decisions. The RSSI macro casts opaque pointers to `struct rtl_priv`, so callers must pass the right object. Enum and constant values must remain aligned with `dm.c` comparisons.

## Test/Build Signals
Compile success confirms macro/prototype compatibility. Runtime validation includes stable dynamic gain, TX power, rate adaptation, RF saving, and Bluetooth coexistence behavior.
