# Research: sources/linux/drivers/net/wireless/broadcom/b43/radio_2059.c

## Purpose
`radio_2059.c` provides Broadcom 2059 radio initialization data and HT-PHY channel-switch tables. It supports programming common radio initialization registers and resolving a frequency to per-channel radio/PHY settings.

## Important APIs/Data Structures
- `r2059_phy_rev1_init` stores `{ register, value }` pairs for PHY revision 1 radio initialization.
- `RADIOREGS` maps compact literals into `struct b43_phy_ht_channeltab_e_radio2059` radio fields.
- `PHYREGS` maps compact literals into the nested HT PHY channel-table fields.
- `b43_phy_ht_channeltab_radio2059` contains frequency-indexed channel settings for 2.4 GHz and 5 GHz channels; comments note that channels 12 and 13 use outdated values from older driver data.
- Public functions are `r2059_upload_inittabs()` and `b43_phy_ht_get_channeltab_e_r2059()`.

## Control Flow
`r2059_upload_inittabs()` switches on `dev->phy.rev`. For revision 1 it selects `r2059_phy_rev1_init`; for any other revision it warns and returns. It writes selected pairs with `b43_radio_write()`, OR-ing each register with `R2059_ALL` so the upload targets all 2059 cores.

`b43_phy_ht_get_channeltab_e_r2059()` linearly scans `b43_phy_ht_channeltab_radio2059` for an exact frequency match and returns the entry pointer or `NULL`.

## Dependencies
- Includes `b43.h` for device/PHY state, `ARRAY_SIZE`, warning helpers, and radio write helpers.
- Includes `radio_2059.h` for register constants and `struct b43_phy_ht_channeltab_e_radio2059`.
- Relies on the nested HT PHY channel table type declared through `phy_ht.h` via the header.

## Integration Points
- HT-PHY initialization calls `r2059_upload_inittabs()` for supported PHY revision 1 hardware.
- HT-PHY channel switching calls `b43_phy_ht_get_channeltab_e_r2059()` to retrieve radio and PHY bandwidth settings for the requested frequency.
- The file bridges b43 core radio writes with static calibration/tuning data extracted from Broadcom driver/MMIO observations.

## Risks
- Only PHY revision 1 is handled by the init upload path; unsupported revisions warn and skip initialization.
- Frequency lookup requires an exact MHz match. Missing or mismatched regulatory channel frequencies return `NULL`.
- Comments explicitly mark channel 12 and 13 values as outdated, which is a correctness risk for those channels.
- The static table is hardware calibration data; normal compile-time checks cannot prove RF correctness.

## Test/Build Signals
- Compilation validates table field names and `R2059_ALL` addressing.
- `ARRAY_SIZE` bounds upload and lookup loops to static table sizes.
- Runtime signals include no warning on PHY rev1 init, non-NULL channel entries for supported frequencies, and stable HT channel tuning on 2059 hardware.
