# Research: sources/linux/drivers/net/wireless/broadcom/b43/radio_2057.c

## Purpose
`radio_2057.c` supplies Broadcom 2057 radio initialization tables and channel-switch lookup data for b43 N-PHY devices. It turns PHY/radio revision combinations and target frequencies into radio register values and PHY SFO configuration entries.

## Important APIs/Data Structures
- Revision-specific init arrays: `r2057_rev4_init`, `r2057_rev5_init`, `r2057_rev5a_init`, `r2057_rev7_init`, `r2057_rev9_init`, and `r2057_rev14_init` store `{ register, value }` upload pairs.
- `r2057_rev8_init` is present but disabled in a TODO block, making rev8 support intentionally unresolved.
- `RADIOREGS7`, `RADIOREGS7_2G`, and `PHYREGS` macros map compact table literals into named fields in the channel-entry structs declared in `radio_2057.h`.
- Channel tables include 2.4 GHz only entries for PHY rev8/radio rev5 and PHY rev17/radio rev14, plus broader entries for PHY rev16/radio rev9.
- Exported functions are `r2057_upload_inittabs()` and `r2057_get_chantabent_rev7()`.

## Control Flow
`r2057_upload_inittabs()` reads `dev->phy.rev` and `dev->phy.radio_rev`, selects the matching init array, warns if no array is available, then iterates through register/value pairs and writes each pair with `b43_radio_write()`.

`r2057_get_chantabent_rev7()` clears both output pointers, selects the correct channel table for the active PHY/radio revision, scans entries for the requested frequency, and returns either a full-band `struct b43_nphy_chantabent_rev7` pointer or a 2 GHz `struct b43_nphy_chantabent_rev7_2g` pointer. If no table family matches, it emits `B43_WARN_ON(1)`.

## Dependencies
- Includes `b43.h` for `struct b43_wldev`, `struct b43_phy`, `ARRAY_SIZE`, warnings, and radio write helpers.
- Includes `radio_2057.h` for register macros, channel-entry structures, and prototypes.
- Includes `phy_common.h`; this file itself primarily uses the b43 PHY state exposed through `b43.h`.

## Integration Points
- N-PHY radio startup code calls `r2057_upload_inittabs()` after identifying a supported PHY/radio revision.
- N-PHY channel switching calls `r2057_get_chantabent_rev7()` to obtain per-channel PLL, logen, TX/RX tuning, and SFO values.
- The returned entry type tells the caller whether it should program the full rev7 layout or the smaller 2 GHz layout.

## Risks
- Unsupported revision combinations leave `table` unset in `r2057_upload_inittabs()` and only warn; callers must not assume every 2057 radio is covered.
- `size` and `len` are only valid when a table is selected. The current code avoids loops when pointers are NULL, but future edits must preserve that pattern.
- Channel tables are literal hardware calibration data, some copied or extracted from driver/MMIO dumps; transcription errors are hard to detect without hardware.
- Disabled rev8 data documents uncertainty about which devices should use it.

## Test/Build Signals
- Compilation validates struct field names used by `RADIOREGS7`, `RADIOREGS7_2G`, and `PHYREGS`.
- `ARRAY_SIZE` keeps upload loops tied to actual static table sizes.
- Runtime signals are successful 2057 radio initialization, absence of `B43_WARN_ON` for supported revisions, and working channel changes at frequencies present in the tables.
