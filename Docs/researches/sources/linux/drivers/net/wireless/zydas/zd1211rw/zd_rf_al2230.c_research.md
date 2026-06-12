# Research: sources/linux/drivers/net/wireless/zydas/zd1211rw/zd_rf_al2230.c

## Purpose
`zd_rf_al2230.c` implements RF programming for AL2230 and AL2230S radios. It provides initialization sequences, per-channel synthesizer tables, radio power transitions, ZD1211 versus ZD1211B variants, and AL2230S-specific register patches.

## Important APIs and Data Structures
The exported entry point is `zd_rf_init_al2230()`, which fills `struct zd_rf` callbacks. Important static tables include `zd1211_al2230_table`, `zd1211b_al2230_table`, `zd1211b_ioreqs_shared_1`, and `ioreqs_init_al2230s`. Callback implementations include `zd1211_al2230_init_hw()`, `zd1211b_al2230_init_hw()`, `zd1211_al2230_set_channel()`, `zd1211b_al2230_set_channel()`, `zd1211*_switch_radio_on()`, and `al2230_switch_radio_off()`.

## Control Flow
Initialization writes PHY control-register tables, applies AL2230S overrides when `chip->al2230s_bit` or `AL2230S_RF` is present, writes RF register vectors, toggles PLL/radio control registers, and finalizes ZD1211B with additional CR203/CR240 and antenna-related writes. Channel changes select the channel table row and program three RF words, with ZD1211B using the faster CR-based RF write path and finalization.

## Dependencies
It depends on `zd_rf.h` for callback contracts, `zd_chip.h` for CR constants and chip feature flags, and `zd_usb.h` indirectly for register I/O request types. It uses `zd_iowrite16a_locked()`, `zd_rfwritev_locked()`, `zd_rfwrite_locked()`, and `zd_rfwritev_cr_locked()`.

## Integration Points
`zd_rf.c` calls `zd_rf_init_al2230()` for `AL2230_RF` and `AL2230S_RF`. `zd_chip_set_channel()` later invokes its `set_channel` callback and may use its generic 6M band-edge patch. `zd_chip` honors `rf->patch_cck_gain = 1` set here.

## Risks
The programming tables are highly hardware-revision specific. AL2230S detection mixes POD bit and RF type, so either source can alter behavior. ZD1211B finalization includes antenna/new-phy conditional writes; regressions may be device-specific. The source segment around the ZD1211B init body should be checked carefully for structural integrity after edits because it is long and table-heavy.

## Test/Build Signals
Build signals include callback symbols resolving and no malformed initializer tables. Runtime signals include RF init success for AL2230/AL2230S devices, working channel changes on all channels 1..14, stable radio on/off transitions, and no regression in 6M edge channels 1 and 11.
