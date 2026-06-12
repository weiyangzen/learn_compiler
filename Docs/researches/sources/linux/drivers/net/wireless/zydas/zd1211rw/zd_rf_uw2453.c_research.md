# Research: sources/linux/drivers/net/wireless/zydas/zd1211rw/zd_rf_uw2453.c

## Purpose
`zd_rf_uw2453.c` implements RF support for UW2453 and MAXIM_NEW-style radios. It contains synthesizer/VCO tables, TX gain mapping, PLL lock probing, autocal fallback, channel programming, radio power transitions, and RF private-state cleanup.

## Important APIs and Data Structures
The exported initializer is `zd_rf_init_uw2453()`. Static tables include `uw2453_std_synth`, `uw2453_synth_divide`, `uw2453_std_vco_cfg`, `uw2453_autocal_synth`, and `uw2453_txgain`. `struct uw2453_priv` stores the selected VCO configuration index, where `-1` means autocal. Main callbacks are `uw2453_init_hw()`, `uw2453_set_channel()`, `uw2453_switch_radio_on()`, `uw2453_switch_radio_off()`, and `uw2453_clear()`.

## Control Flow
Initialization writes PHY registers and RF setup values, enters mode transitions, then tries standard VCO configurations on channel 1. It writes synthesizer and VCO settings, acknowledges/checks the interrupt register, records the first locking configuration, or falls back to autocal. Channel changes program synthesizer values, write the selected VCO configuration or autocal value, restore RX/TX mode, apply common control-register values, set TX gain from EEPROM-derived power integration values, and update CR203.

## Dependencies
The file depends on `zd_chip.h` for register constants, calibration arrays, and RF write helpers; `zd_rf.h` for callback contracts; and kernel allocation for `rf->priv`.

## Integration Points
`zd_rf.c` selects this driver for `UW2453_RF` and `MAXIM_NEW_RF`. `zd_chip_set_channel()` calls its channel callback but skips generic chip power-integration updates because this initializer sets `rf->update_channel_int = 0`; UW2453 handles TX gain internally.

## Risks
PLL lock probing depends on interrupt register semantics and table ordering. If no lock is found, autocal mode is used and later channel behavior differs. TX gain mapping silently returns success for out-of-range power values after a debug message, which may reduce transmit power correctness. Private allocation must be released through `clear()`.

## Test/Build Signals
Build signals include successful allocation helper resolution and table bounds. Runtime signals include PLL lock/debug messages, autocal fallback handling, channel changes across channel pairs, TX gain writes matching EEPROM values, and clean unload without leaking `rf->priv`.
