# Research: sources/linux/drivers/net/wireless/zydas/zd1211rw/zd_rf_rf2959.c

## Purpose
`zd_rf_rf2959.c` implements support for the RF2959 transceiver on original ZD1211 devices. It defines per-channel RF programming values, a PHY/RF initialization sequence, channel programming, and radio power transitions.

## Important APIs and Data Structures
The exported entry point is `zd_rf_init_rf2959()`. Static data includes `rf2959_table`, mapping channels 1..14 to two RF register writes. The active callbacks are `rf2959_init_hw()`, `rf2959_set_channel()`, `rf2959_switch_radio_on()`, and `rf2959_switch_radio_off()`. There is also a disabled `#if 0` register decoder useful as documentation for RF2959 bitfields.

## Control Flow
Initialization writes a PHY register table, then writes an RF vector containing IFPLL, RFPLL, TX/RX, power-control, and calibration-related values. Channel changes write the two channel-specific RF words from `rf2959_table`. Radio-on writes CR10/CR11 to active values; radio-off writes different CR10/CR11 values. `zd_rf_init_rf2959()` rejects ZD1211B devices before assigning callbacks.

## Dependencies
It depends on `zd_chip.h` for CR constants, ZD1211B detection, and register/RF write helpers, plus `zd_rf.h` for the RF callback interface.

## Integration Points
`zd_rf.c` selects this file for `RF2959_RF`. `zd_chip_set_channel()` invokes its channel callback and then chip-level calibration as allowed by generic RF flags. Radio power callbacks are called through `zd_chip_switch_radio_on/off()`.

## Risks
The implementation explicitly does not support RF2959 with ZD1211B, so devices reporting that combination fail probe/init. RF2959 uses the older direct RF write path rather than CR-based writes. The source snapshot should be compiled: the visible function block around `rf2959_set_channel()` must retain its signature and braces because adjacent output showed only the body in one slice.

## Test/Build Signals
Build validation should confirm `rf2959_set_channel()` is syntactically intact and the initializer resolves. Runtime validation requires an original ZD1211+RF2959 device, successful init, channel changes 1..14, radio off/on behavior, and no probe path accepting RF2959 on ZD1211B.
