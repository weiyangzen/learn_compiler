# Research: sources/linux/drivers/net/wireless/ath/ath9k/btcoex.c

## Purpose
`btcoex.c` programs hardware Bluetooth coexistence policy for ath9k chipsets. It selects 2-wire, 3-wire, or MCI coexistence, configures GPIO routing, initializes mode and weight registers, enables/disables coexistence, and adjusts WLAN/BT priority weighting through stomp modes.

## Important APIs/Data Structures
- Exported APIs include `ath9k_hw_init_btcoex_hw()`, `ath9k_hw_btcoex_init_scheme()`, `ath9k_hw_btcoex_init_2wire()`, `ath9k_hw_btcoex_init_3wire()`, `ath9k_hw_btcoex_deinit()`, `ath9k_hw_btcoex_init_mci()`, `ath9k_hw_btcoex_set_weight()`, `ath9k_hw_btcoex_enable()`, `ath9k_hw_btcoex_disable()`, `ath9k_hw_btcoex_bt_stomp()`, and `ath9k_hw_btcoex_set_concur_txprio()`.
- Private `struct ath_btcoex_config` contains default timing, polarity, quiet-collision, and slotting options.
- Static weight tables `ar9003_wlan_weights` and `mci_wlan_weights` encode WLAN priority patterns for stomp levels.
- `struct ath_btcoex_hw` in `btcoex.h` is the persistent hardware policy store.

## Control Flow
- Scheme initialization first honors global `common->btcoex_enabled`, then chooses MCI for capable hardware, 3-wire for AR9300+ or AR9285, and 2-wire for other AR9280+ chips.
- 2-wire and 3-wire init paths configure GPIO input muxes and request BT active/priority pins.
- `ath9k_hw_init_btcoex_hw()` builds register images for coexistence mode fields, with SOC and AR9300 polarity/timing differences.
- `ath9k_hw_btcoex_set_weight()` either writes legacy packed weights or fills AR9300/MCI weight arrays, optionally patching concurrent TX priority bytes.
- Enable dispatches by scheme, writes registers/GPIO outputs, and marks `enabled`; disable clears GPIO/register state or applies the MCI disable sequence.

## Dependencies
- Depends on `hw.h`, register macros, GPIO request/free APIs, chip revision predicates, and `ath9k_hw_get_btcoex_scheme()`.
- Uses constants and structures from `btcoex.h`.
- Exports symbols for use by ath9k core and other hardware setup paths.

## Integration Points
- Connects hardware capabilities (`ATH9K_HW_CAP_MCI`, revision predicates, SOC detection) to BT coexistence behavior.
- MCI fields initialized here are consumed by later MCI message/recovery logic outside this file.
- Debug and runtime policy layers can call stomp/weight helpers to adapt WLAN priority under BT activity.

## Risks
- Register programming is chipset-specific; wrong revision predicates or GPIO numbers can break WLAN/BT arbitration.
- Concurrent TX priority mutates packed bytes in weight tables and can silently mis-prioritize traffic if indices shift.
- Disable paths differ for MCI and non-MCI hardware; incomplete cleanup can leave GPIO output or weights active.
- MCI default channel bitmaps and config constants are opaque hardware contract values.

## Test/Build Signals
- Compile coverage requires BT coexistence symbols and hardware register definitions.
- Runtime signals are coexistence behavior, GPIO ownership, debug category `BTCOEX`, and debugfs `btcoex`/BT antenna controls when enabled.
