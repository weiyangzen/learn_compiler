# Research: sources/linux/drivers/net/wireless/broadcom/b43/radio_2055.h

## Purpose

`radio_2055.h` defines the Broadcom 2055 radio register namespace and the public data/API contract for N-PHY revision 2 channel table support. It is the header counterpart to `radio_2055.c`.

The file lets N-PHY code refer to radio registers symbolically and consume channel switch entries with named radio and PHY fields.

## Important APIs/Data Structures

- `B2055_*` macros map 2055 radio register names to numeric register indices. The set covers spare/power-down controls, PLL/VCO/calibration registers, LGEN/LGBUF controls, per-core RX/TX RF/baseband controls, RSSI controls, PA/TSSI/IQ calibration registers, and selected gain/spare registers.
- `struct b43_nphy_channeltab_entry_rev2` contains:
  - `channel`
  - `freq`
  - `unk2`
  - radio register values for PLL reference/modulation, VCO, PLL loop filter, LGBUF/LGEN tuning, and core 1/core 2 RX/TX fields
  - `struct b43_phy_n_sfo_cfg phy_regs` for PHY-side channel switch programming
- `b2055_upload_inittab()` uploads default 2055 radio register values for either 5 GHz or 2.4 GHz, optionally ignoring per-entry upload flags.
- `b43_nphy_get_chantabent_rev2()` looks up the static N-PHY revision 2 channel entry for a channel number.

## Control Flow

The header declares the data shape used by runtime channel/radio code:

1. Radio initialization code chooses band and calls `b2055_upload_inittab()`.
2. Channel switch code asks `b43_nphy_get_chantabent_rev2()` for a channel entry.
3. The caller applies the returned radio fields to `B2055_*` registers and the nested PHY SFO fields to N-PHY registers.

## Dependencies

- Includes `<linux/types.h>` for fixed-width integer and boolean types.
- Includes `tables_nphy.h` for `struct b43_phy_n_sfo_cfg`.
- Uses `struct b43_wldev` in API prototypes; the type is supplied by including b43 headers before or through implementation files.

## Integration Points

- `radio_2055.c` implements the declared functions and populates the channel table using this structure.
- N-PHY initialization and channel-switching code consume the exported functions.
- The register definitions correspond to table indices in `b2055_inittab[]`; maintaining this alignment is required for correct radio programming.
- The channel-entry PHY fields connect 2055 radio programming with N-PHY table/register programming.

## Risks

- Register numeric constants are hardware ABI. Changing a value changes which radio register is programmed.
- The channel-entry structure field order must stay synchronized with `RADIOREGS()` and `PHYREGS()` initializers in `radio_2055.c`.
- `unk2` is explicitly not understood by the local comments, so changes involving that field require extra caution and hardware validation.
- The API returns a pointer to static const data; callers must not modify it and must handle `NULL` on lookup failure.

## Test/Build Signals

- Build coverage comes from `radio_2055.c` and from any N-PHY code including this header.
- Compiler checks catch missing fields in channel table initializers if the structure changes.
- Runtime signals include successful radio init table upload and channel switching on 2055-based N-PHY devices.
- Static review should verify one-to-one consistency between symbolic `B2055_*` register indices and the inittab entries that use them.
