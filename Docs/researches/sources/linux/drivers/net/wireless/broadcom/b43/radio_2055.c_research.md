# Research: sources/linux/drivers/net/wireless/broadcom/b43/radio_2055.c

## Purpose

`radio_2055.c` contains Broadcom 2055 radio data tables used by the b43 N-PHY implementation. It provides the default radio initialization table and the N-PHY revision 2 channel switch table, plus helper functions to upload selected default register values and look up a channel table entry.

Most of the file is static data: radio register defaults for 2.4 GHz and 5 GHz operation, and per-channel radio/PHY programming values.

## Important APIs/Data Structures

- `struct b2055_inittab_entry` stores a 5 GHz value, a 2.4 GHz value, and flags for one radio register.
- Flags:
  - `B2055_INITTAB_ENTRY_OK` marks table entries that are valid.
  - `B2055_INITTAB_UPLOAD` marks entries normally uploaded by default.
- `UPLOAD` and `NOUPLOAD` are initializer shorthands for valid entries with or without the upload flag.
- `b2055_inittab[]` is indexed by radio register number and contains default values for named and numeric 2055 radio registers.
- `RADIOREGS(...)` expands per-channel radio values into the field names of `struct b43_nphy_channeltab_entry_rev2`.
- `PHYREGS(...)` expands per-channel PHY bandwidth/SFO configuration fields.
- `b43_nphy_channeltab_rev2[]` maps channel numbers to frequency, an unknown numeric value, radio PLL/VCO/LGEN/LGBUF/TX/RX programming fields, and six PHY register values.
- Public functions:
  - `b2055_upload_inittab()` writes selected default table values to the radio.
  - `b43_nphy_get_chantabent_rev2()` returns the channel-table entry for a requested channel or `NULL`.

## Control Flow

Initialization table upload:

1. `b2055_upload_inittab()` loops over every slot in `b2055_inittab`.
2. It skips entries without `B2055_INITTAB_ENTRY_OK`.
3. It writes entries if they have `B2055_INITTAB_UPLOAD` or if `ignore_uploadflag` is true.
4. It chooses `ghz5` or `ghz2` based on the `ghz5` argument.
5. It writes the value with `b43_radio_write16(dev, register_index, value)`.
6. Every fourth write, it reads `B43_MMIO_MACCTL` to flush posted writes.

Channel lookup:

1. `b43_nphy_get_chantabent_rev2()` scans `b43_nphy_channeltab_rev2[]` linearly.
2. It returns the first entry whose `.channel` matches the requested channel.
3. If no entry matches, it returns `NULL`.

## Dependencies

- Includes `b43.h` for device types, MMIO helpers, and radio write helpers.
- Includes `radio_2055.h` for register definitions and the channel-entry structure declaration.
- Includes `phy_common.h` for shared PHY definitions.
- Depends on `tables_nphy.h` indirectly through `radio_2055.h` for `struct b43_phy_n_sfo_cfg`.
- Uses `ARRAY_SIZE()` and b43 MMIO/radio access helpers.

## Integration Points

- N-PHY radio initialization code calls `b2055_upload_inittab()` to seed 2055 radio registers for the active band.
- N-PHY channel switching code calls `b43_nphy_get_chantabent_rev2()` and then writes the returned radio and PHY fields to hardware.
- Register names in `radio_2055.h` must align with the indices used in `b2055_inittab[]`.

## Risks

- The channel table is static hardware programming data. A wrong field value can break only a narrow channel/band combination and may be hard to detect without hardware.
- `b43_nphy_get_chantabent_rev2()` is linear and returns `NULL`; callers must handle unsupported channels before dereferencing.
- `b2055_upload_inittab()` can force-upload `NOUPLOAD` entries if `ignore_uploadflag` is true. That mode should be used only when the caller intentionally wants a full table write.
- The flush cadence is every four writes. If hardware requires stricter ordering for a future change, this routine would need adjustment.
- Numeric table indices for registers not named in the header are more fragile than symbolic entries.

## Test/Build Signals

- Build failures catch mismatches between the table initializers and `struct b43_nphy_channeltab_entry_rev2`.
- Functional signals require N-PHY hardware: successful 2055 radio initialization, channel switching across 2.4 GHz channels 1-14 and supported 5 GHz channels, stable association, and absence of radio calibration failures.
- A lightweight static check can verify that lookup succeeds for every channel listed in `b43_nphy_channeltab_rev2[]` and fails cleanly for absent channels.
