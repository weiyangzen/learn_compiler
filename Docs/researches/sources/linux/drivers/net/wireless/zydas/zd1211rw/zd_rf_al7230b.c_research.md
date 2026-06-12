# Research: sources/linux/drivers/net/wireless/zydas/zd1211rw/zd_rf_al7230b.c

## Purpose
`zd_rf_al7230b.c` implements RF programming for AL7230B radios, including ZD1211 and ZD1211B-specific PHY/RF initialization, channel tuning, radio power control, and a special 6M band-edge patch for ZD1211B.

## Important APIs and Data Structures
The exported initializer is `zd_rf_init_al7230b()`. Static RF tables include `chan_rv`, `std_rv`, `rv_init1`, `rv_init2`, and `ioreqs_sw`. Callback functions include `zd1211_al7230b_init_hw()`, `zd1211b_al7230b_init_hw()`, `zd1211_al7230b_set_channel()`, `zd1211b_al7230b_set_channel()`, `zd1211*_switch_radio_on()`, `al7230b_switch_radio_off()`, and `zd1211b_al7230b_patch_6m()`.

## Control Flow
Initialization programs a large PHY register sequence, toggles PLL-off/PLL-on states, writes standard RF vectors and channel-1 RF values, and finalizes control-register state. ZD1211B uses different PHY tables depending on `chip->new_phy_layout`, then calls a finalizer that may adjust antenna-related CR9 values. Channel changes power down PLL, rewrite standard RF values, apply switch register writes, program the selected channel row, then power up/finalize.

## Dependencies
The file depends on `zd_chip.h` CR constants and helper APIs, `zd_rf.h` callback contracts, and locked register/RF write helpers implemented by `zd_chip.c` and `zd_usb.c`.

## Integration Points
`zd_rf.c` selects this file for `AL7230B_RF`. `zd_chip_set_channel()` wraps the RF callback with chip-level calibration and optional band-edge patching. For ZD1211B, this file provides its own `patch_6m_band_edge`; for original ZD1211, it uses `zd_rf_generic_patch_6m()`.

## Risks
ZD1211B old/new PHY layout paths diverge, so POD parsing in `zd_chip.c` materially changes radio programming. Band-edge patch comments note channel 11 is not universally a regulatory edge, so regulatory-domain assumptions are embedded. Long magic tables create high risk for accidental value drift.

## Test/Build Signals
Build should verify all static callback functions and arrays compile cleanly. Runtime signals include initialization success for AL7230B, channel tuning across edge and middle channels, working ZD1211B new/old PHY layouts, and RF power transitions without stuck PLL or lost receive sensitivity.
