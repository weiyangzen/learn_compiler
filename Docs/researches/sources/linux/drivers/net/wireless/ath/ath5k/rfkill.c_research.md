# Research: sources/linux/drivers/net/wireless/ath/ath5k/rfkill.c

## Purpose
This file implements ath5k hardware RFKILL switch support through the GPIO pin and polarity advertised in EEPROM. It reports hardware block state to cfg80211/wiphy and configures GPIO interrupts for switch changes.

## Important APIs/Data Structures
- `ath5k_rfkill_hw_start()` initializes RFKILL GPIO state, tasklet handling, and interrupt polarity.
- `ath5k_rfkill_hw_stop()` disables RFKILL interrupts, kills the tasklet, and drives the RFKILL output state during shutdown.
- `ath5k_rfkill_disable()` and `ath5k_rfkill_enable()` program the GPIO as output and drive it opposite or equal to EEPROM polarity.
- `ath5k_rfkill_set_intr()` configures the GPIO as input and arms an interrupt on the opposite edge from the current value.
- `ath5k_is_rfkill_set()` reads the GPIO and compares it with configured polarity.
- `ath5k_tasklet_rfkill_toggle()` is the deferred interrupt-side handler that calls `wiphy_rfkill_set_hw_state()`.

## Control Flow
Start reads `ee_rfkill_pin` and `ee_rfkill_pol` from EEPROM capabilities, sets up the tasklet, disables the RFKILL output, and, if the EEPROM header says RFKILL is present, enables GPIO interrupt handling. Interrupt code elsewhere schedules the tasklet; the tasklet reads the GPIO and updates the wiphy hardware block state. Stop disables the interrupt if supported, synchronously kills the tasklet, and enables RFKILL so the radio/LED state is off during shutdown.

## Dependencies
This file depends on ath5k GPIO helpers, EEPROM capability fields, the `AR5K_EEPROM_HDR_RFKILL()` predicate, ath5k debug macros, tasklet APIs, and cfg80211's `wiphy_rfkill_set_hw_state()`.

## Integration Points
- Called by ath5k hardware start/stop lifecycle code.
- Relies on interrupt dispatch code to schedule `ah->rf_kill.toggleq` when the RFKILL GPIO changes.
- Reports state through `ah->hw->wiphy`, integrating the low-level GPIO switch with Linux rfkill/cfg80211 state.
- Uses EEPROM-provided GPIO/polarity rather than board-specific hardcoding.

## Risks
- GPIO direction changes are delicate; the code comments note that setting GPIO input in `ath5k_is_rfkill_set()` can disable RFKILL on some hardware.
- Incorrect polarity or pin data from EEPROM will invert or misreport the block state.
- Interrupt edge programming depends on the current GPIO value; stale values can miss a transition until the next edge.
- Stop intentionally enables RFKILL to turn off Wi-Fi LED/radio state, so shutdown semantics differ from the helper name alone.

## Test/Build Signals
- Build coverage requires ath5k GPIO, tasklet, and cfg80211 rfkill APIs.
- Runtime signals include correct initial hardware block state, switch toggles reflected in `rfkill list`, no missed interrupts across repeated toggles, and clean tasklet teardown during device removal.
