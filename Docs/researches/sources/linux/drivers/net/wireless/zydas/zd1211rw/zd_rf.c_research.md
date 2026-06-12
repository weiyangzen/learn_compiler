# Research: sources/linux/drivers/net/wireless/zydas/zd1211rw/zd_rf.c

## Purpose
`zd_rf.c` is the generic RF dispatch layer. It maps EEPROM/POD RF type IDs to names and initializes the appropriate RF-specific driver, then provides common wrappers for channel changes, radio on/off, and optional 6M band-edge patching.

## Important APIs and Data Structures
The central data structure is `struct zd_rf` from `zd_rf.h`, containing RF type, cached channel, option bits, private data, and function pointers. Public APIs include `zd_rf_name()`, `zd_rf_init()`, `zd_rf_clear()`, `zd_rf_init_hw()`, `zd_rf_scnprint_id()`, `zd_rf_set_channel()`, `zd_switch_radio_on()`, `zd_switch_radio_off()`, `zd_rf_patch_6m_band_edge()`, and `zd_rf_generic_patch_6m()`.

## Control Flow
`zd_rf_init()` zeroes state and defaults `update_channel_int` to true. `zd_rf_init_hw()` selects an RF implementation by type, assigns RF function pointers through the selected initializer, stores `rf->type`, locks PHY registers, runs `rf->init_hw()`, and unlocks PHY registers. Channel and radio wrappers assert that the chip mutex is held, validate channel range where applicable, call the RF-specific function pointer, and update cached channel only on success.

## Dependencies
It depends on `zd_rf.h` for RF IDs and callbacks, `zd_chip.h` for chip conversion and PHY locking, and the RF-specific implementation files for AL2230, AL7230B, RF2959, and UW2453/MAXIM_NEW.

## Integration Points
`zd_chip_init_hw()` calls `zd_rf_init_hw()` after reading RF type from POD. `zd_chip_set_channel()` calls `zd_rf_set_channel()` before chip-level calibration patches. RF-specific files call back into `zd_chip` register helpers for all hardware writes.

## Risks
Unsupported RF IDs return `-ENODEV`, so EEPROM type parsing must be correct. The function-pointer table is set by initializers; missing callbacks would cause null dereferences later. The wrapper assumes correct lock ordering: chip mutex first, then PHY register lock around RF operations.

## Test/Build Signals
Build signals include all referenced RF initializer symbols resolving. Runtime signals include correct RF name logging, successful initialization for supported RF types, channel rejection outside 1..14, and clean `clear()` handling for RFs with private allocations.
