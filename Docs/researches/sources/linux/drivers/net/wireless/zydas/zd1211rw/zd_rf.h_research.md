# Research: sources/linux/drivers/net/wireless/zydas/zd1211rw/zd_rf.h

## Purpose
`zd_rf.h` defines the RF abstraction used by the ZD1211RW chip layer. It enumerates known RF type IDs, sets RF register bit widths, declares `struct zd_rf`, and exposes generic and chip-specific RF initialization APIs.

## Important APIs and Data Structures
`struct zd_rf` stores the RF type, current channel, flags for chip-level calibration and CCK-gain patching, optional private data, and callbacks: `init_hw`, `set_channel`, `switch_radio_on`, `switch_radio_off`, `patch_6m_band_edge`, and `clear`. Constants include RF type IDs such as `AL2230_RF`, `AL7230B_RF`, `UW2453_RF`, and `RF2959_RF`, plus `RF_REG_BITS`, `RF_VALUE_BITS`, and `RF_RV_BITS`. The `RF_CHANNEL(ch)` macro maps channel numbers to zero-based designated initializers.

## Control Flow
The header does not implement full control flow, but its callbacks define the sequence driven by `zd_rf.c`: init selects callbacks, channel changes call `set_channel`, power transitions call radio callbacks, and optional patching calls `patch_6m_band_edge`.

## Dependencies
It is intentionally lightweight and does not include chip definitions directly. Implementations include both this header and `zd_chip.h` to convert `struct zd_rf` back to chip state.

## Integration Points
`zd_chip.h` embeds `struct zd_rf`; `zd_rf.c` dispatches through it; RF implementation files populate it. The `zd_rf_should_update_pwr_int()` and `zd_rf_should_patch_cck_gain()` inline helpers control whether `zd_chip_set_channel()` applies chip-level calibration and EEPROM CCK-gain patches.

## Risks
The callback contract assumes all operations happen with `chip->mutex` held and, for many paths, PHY registers unlocked/locked by the caller. Incorrect `update_channel_int` behavior can duplicate or skip calibration writes, especially for UW2453, which has its own TX gain logic.

## Test/Build Signals
Build checks should verify every declared initializer has exactly one implementation. Runtime validation should confirm each supported RF type initializes callbacks, reports the expected RF name, and handles channel/radio operations without null callback access.
