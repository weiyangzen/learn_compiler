# Research: sources/linux/drivers/net/wireless/broadcom/b43/tables_lpphy.c

## Purpose

This file provides the Broadcom b43 LP-PHY table payloads and the helper routines that load them into radio and PHY table hardware. It covers two kinds of initialization: 2062/2063 radio register init tables selected by band, and LP-PHY table programming selected by PHY revision, chip revision, board flags, and current band.

The implementation is mostly static data plus thin programming loops. Runtime code translates encoded LP table offsets into writes through `B43_LPPHY_TABLE_ADDR`, `B43_LPPHY_TABLEDATALO`, and `B43_LPPHY_TABLEDATAHI`, then uses those primitives to initialize calibration, gain, power-control, PAPD, filter, and TX gain lookup tables.

## Important APIs/Data Structures

`struct b206x_init_tab_entry` is the local radio-init table row format. Each row carries a radio register `offset`, separate `value_a` and `value_g` settings, and `B206X_FLAG_A`/`B206X_FLAG_G` bits that determine whether the row applies to 5 GHz/A mode, 2 GHz/G mode, or both.

`b2062_init_tab` and `b2063_init_tab` are static radio register tables. Many zero/default rows are intentionally commented out, leaving only register writes that this driver explicitly applies.

`b43_lptab_read()`, `b43_lptab_write()`, `b43_lptab_read_bulk()`, and `b43_lptab_write_bulk()` are the central LP table accessors. They expect offsets encoded with `B43_LPTAB8()`, `B43_LPTAB16()`, or `B43_LPTAB32()` from the header, derive access width from `B43_LPTAB_TYPEMASK`, strip the type bits, warn if the hardware address exceeds `0xFFFF`, then read or write the appropriate low/high PHY data registers.

The static `lpphy_*_table` arrays contain hardware lookup values for signal squelch, noise scaling, CRS gain/NFT, filter control, power-save control, PLL fraction, IQ/LO calibration, OFDM/CCK gain, gain deltas, TX power control, gain indexes, auxiliary gain indexes, gain values, software control, high-frequency settings, PAPD EPS/multiplier values, and revision/band/PA-specific TX gain settings.

`struct lpphy_tx_gain_table_entry`, declared in the header and consumed here, describes one TX gain entry with `gm`, `pga`, `pad`, `dac`, and `bb_mult` fields. Revision-specific write helpers pack these fields into the hardware table word layout.

## Control Flow

`b2062_upload_init_table()` and `b2063_upload_init_table()` iterate over their respective static init tables. For each row they call `b43_current_band(dev->wl)`; in 2 GHz mode they require `B206X_FLAG_G` and write `value_g`, while other bands require `B206X_FLAG_A` and write `value_a`, using `b43_radio_write()`.

Single LP table reads and writes decode the access width, program `B43_LPPHY_TABLE_ADDR`, and use low data for 8-bit/16-bit access. For 32-bit access, reads combine high then low 16-bit register reads into a `u32`; writes send high then low portions. The bulk variants program the table address once, then repeatedly read/write sequential table entries through the data registers and advance a byte pointer by the typed element size.

`lpphy_rev0_1_table_init()` is for PHY revisions below 2. It writes the common small tables, revision 0 or revision 1 OFDM/CCK gain tables into LP tables 13 and 12, then gain delta and TX power-control tables. It warns if called on revision 2 or newer.

`lpphy_rev2plus_table_init()` is for PHY revisions 2 and newer. It first clears 704 entries in 32-bit table 7, then writes the revision 2-plus table set. For chip ID `0x4325` revision `0`, it overwrites selected gain index/value tables with A0-specific variants. It warns if called on older PHY revisions.

`lpphy_write_gain_table()` dispatches to the revision-specific packing routine. Revisions 0 and 1 write packed `pad/pga/gm/dac` data and `bb_mult` data into 32-bit table 10 at offsets `0xC0 + offset` and `0x140 + offset`. Revisions 2 and newer write table 7 at the same logical offsets, add band/revision-dependent high bits to the first word, and include `dac` in the second word.

`lpphy_init_tx_gain_table()` chooses one of the 128-entry TX gain arrays. Revision 0 and 1 use NOPA/HGPA tables if board flags request them, otherwise pick 2 GHz or 5 GHz tables by current band. Revision 2-plus uses the NOPA table only for `B43_BFH_NOPA`, otherwise selects the band-specific revision 2 table.

## Dependencies

The file includes `b43.h`, `tables_lpphy.h`, `phy_common.h`, and `phy_lp.h`. Those headers provide `struct b43_wldev`, PHY/radio accessors, LP-PHY register constants, table-offset macros, current-band helpers, board flag constants, and radio register symbolic offsets such as `B2062_*` and `B2063_*`.

It depends on kernel-style helpers and types including `u8`, `u16`, `u32`, `ARRAY_SIZE`, and `B43_WARN_ON`. Band decisions use `NL80211_BAND_2GHZ` and `NL80211_BAND_5GHZ`. Board configuration comes from `dev->dev->bus_sprom`, specifically `boardflags_hi` and `boardflags_lo`.

Hardware-facing dependencies are `b43_radio_write()`, `b43_phy_write()`, and `b43_phy_read()`. Correct behavior assumes the LP-PHY table address auto-increments or otherwise advances as expected when repeatedly accessing the table data registers after one address write in the bulk helpers.

## Integration Points

LP-PHY setup code elsewhere in the b43 driver should call the radio upload functions when initializing 2062 or 2063 radio parts, then call the revision-appropriate LP table initialization routine, then initialize the TX gain table for the active band and board configuration.

The public functions are declared in `tables_lpphy.h`, so other LP-PHY implementation files can use this module without knowing the static table contents. The macros `B43_LPTAB_TXPWR_R2PLUS` and `B43_LPTAB_TXPWR_R0_1` in the header encode the expected TX power lookup table locations that correspond to the revision split implemented here.

TX gain integration is sensitive to `dev->phy.rev`, `dev->dev->chip_id`, `dev->dev->chip_rev`, `b43_current_band(dev->wl)`, and SPROM board flags. These inputs determine which static payload reaches the hardware.

## Risks

The table payloads are opaque hardware constants. A one-value error can affect radio calibration, TX power, receive gain, or band-specific operation while still compiling cleanly.

Bulk access casts a byte pointer to `u16 *` and `u32 *`. The local static arrays are naturally aligned, but callers passing arbitrary buffers must respect the typed-array contract documented in the header. Misaligned buffers may be unsafe on architectures with strict alignment.

The bulk functions do not validate that `offset + nr_elements` stays within the target hardware table, and the TX gain bulk helper loops from `offset` to `count` while indexing `table[i]`. This works for the current calls with `offset == 0` and `count == 128`, but it is not a generic "write count elements from this pointer" API.

Revision gating is warning-only. Calling the wrong initialization function for a PHY revision still writes tables after emitting `B43_WARN_ON`.

The 32-bit data register ordering is part of the hardware contract. Changing high/low read or write order would alter programmed values. The bulk helpers also rely on host-endian typed arrays rather than byte streams.

The visible source has an unusually indented closing brace in `lpphy_rev0_1_table_init()` after the revision 1 table writes. It appears to close the `else` block, but formatting makes this area worth treating carefully during future edits.

## Test/Build Signals

A normal kernel/module build with the b43 driver enabled is the primary compile signal. Useful checks include warnings for missing prototypes, type-width mismatches, enum/constant availability, and alignment-related compiler diagnostics.

Runtime validation requires LP-PHY hardware or emulation because the core behavior is register programming. Practical signals are successful b43 probe/init on supported LP-PHY devices, absence of `B43_WARN_ON` revision/type warnings, correct band switching behavior, stable association/traffic, and no radio calibration or TX power regressions.

Focused code review should verify that every public function declared in `tables_lpphy.h` is defined here, all static table writes use the intended `B43_LPTAB8/16/32` width, and every `ARRAY_SIZE()` matches the intended hardware table range.
