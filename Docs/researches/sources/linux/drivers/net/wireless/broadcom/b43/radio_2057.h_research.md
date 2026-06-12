# Research: sources/linux/drivers/net/wireless/broadcom/b43/radio_2057.h

## Purpose
`radio_2057.h` defines the Broadcom 2057 radio register namespace and public channel-table structures used by N-PHY 2057 implementation code. It is the type and macro boundary between generic N-PHY code and 2057-specific tuning data.

## Important APIs/Data Structures
- `R2057_*` macros name common, core0, core1, calibration, PLL, logen, TX, RX, RSSI, TSSI, AFE, override, and revision-specific radio registers.
- `R2057_VCM_MASK` identifies the VCM field mask used by calibration/control code.
- `struct b43_nphy_chantabent_rev7` stores a full channel entry with frequency, radio PLL/logen/TX/RX/LNA tuning fields for both cores, and `struct b43_phy_n_sfo_cfg` PHY fields.
- `struct b43_nphy_chantabent_rev7_2g` stores a smaller 2.4 GHz specific entry without 5 GHz fields.
- Declared functions are `r2057_upload_inittabs()` and `r2057_get_chantabent_rev7()`.

## Control Flow
The header provides no executable logic. It shapes runtime flow by requiring callers of `r2057_get_chantabent_rev7()` to pass two output pointer slots, one for the full entry form and one for the 2 GHz-only form. The implementation chooses which pointer is populated based on the active PHY/radio revision and target frequency.

## Dependencies
- Includes `<linux/types.h>` for `u8`, `u16`, and related kernel integer types.
- Includes `tables_nphy.h` for `struct b43_phy_n_sfo_cfg`.
- Function declarations depend on `struct b43_wldev`, supplied by consuming b43 core headers.

## Integration Points
- `radio_2057.c` fills the declared structures with channel tables and implements the declared APIs.
- N-PHY channel setup uses these structs to know which named 2057 radio registers to program.
- Radio initialization code uses register macros when writing direct 2057 register values.

## Risks
- The register map is large and hardware-specific; a wrong numeric macro can cause a valid build but incorrect RF behavior.
- The full and 2 GHz channel structures have similar but different layouts. Callers must check which output pointer was filled.
- Revision-specific `R2057v7_*` macros are mixed with common `R2057_*` names, so callers must respect revision applicability.

## Test/Build Signals
- Header guard `B43_RADIO_2057_H_` protects against repeated inclusion.
- Building `radio_2057.c` verifies that table initializer macros and struct fields remain synchronized.
- Real validation requires supported N-PHY 2057 hardware because most failures would manifest as channel tuning, PLL, calibration, or RF performance issues.
