# Research: sources/linux/drivers/net/wireless/broadcom/b43/tables_nphy.c

## Purpose

`tables_nphy.c` provides the Broadcom b43 N-PHY table payloads, hardware table access helpers, revision-specific table initialization, and N-PHY calibration/override lookup data. Most of the file is static numeric table content used to seed PHY lookup tables for frame structure, pilots, noise variance, gain control, IQ/LO compensation, transmit gain, RF power offsets, and RF control override behavior.

## Important APIs/Data Structures

- Public table I/O helpers: `b43_ntab_read`, `b43_ntab_read_bulk`, `b43_ntab_write`, and `b43_ntab_write_bulk` decode `B43_NTAB_*` offset encodings and access `B43_NPHY_TABLE_ADDR`, `B43_NPHY_TABLE_DATALO`, and `B43_NPHY_TABLE_DATAHI`.
- Public init selector: `b43_nphy_tables_init` dispatches to revision-specific initializers for rev0, rev3, rev7, and rev16+ N-PHY devices.
- Public lookup helpers: `b43_nphy_get_tx_gain_table`, `b43_ntab_get_rf_pwr_offset_table`, `b43_nphy_get_gain_ctl_workaround_ent`, and `b43_nphy_get_rf_ctl_over_rev7` return calibration data selected by PHY revision, radio revision, band, SPROM flags, and override selector.
- Exported calibration arrays include `b43_ntab_papd_pga_gain_delta_ipa_2g`, `tbl_iqcal_gainparams`, `ladder_lo`, `ladder_iq`, `loscale`, TX IQ/LO calibration command arrays, and RF control override tables declared in `tables_nphy.h`.
- `assert_ntab_array_sizes` uses `BUILD_BUG_ON` and `ARRAY_SIZE` to tie legacy table arrays to the size macros in the header.

## Control Flow

The low-level read/write helpers first split the encoded offset into a type tag and a 16-bit table address, write the table address register, and then read or write one or two data registers depending on 8-, 16-, or 32-bit width. Bulk variants set the address once and rely on hardware auto-increment, with BCM43224 rev1 workarounds that force extra reads/address rewrites for affected tables.

Initialization begins in `b43_nphy_tables_init`, which chooses the correct revision path. Rev0 uploads the original static tables during full init and always refreshes volatile BDI, pilot lookup, gain, estimate/adjust power, IQ, and LO feedthrough tables. Rev3 and rev7+ use newer `_R3` table addresses and the shared LUT upload helper, while rev7 and rev16+ use the R7 noise/TMAP variants where applicable. Volatile antenna software-control data comes from SPROM `antswlut`; unsupported values log an error or warn.

Transmit gain table selection first sends pre-rev3 devices to the rev0/1/2 table. Rev3+ devices choose between internal PA and external PA flows based on `dev->phy.n->ipa2g_on`/`ipa5g_on`, current band, PHY revision, radio revision, chip id, and SPROM external PA gain values. RF power offset selection is narrower and currently supports specific rev16/rev17 plus radio-revision combinations.

## Dependencies

- Includes `b43.h`, `tables_nphy.h`, `phy_common.h`, and `phy_n.h`.
- Uses b43 PHY register helpers (`b43_phy_read`, `b43_phy_write`) and diagnostics (`B43_WARN_ON`, `b43err`).
- Depends on `struct b43_wldev`, `struct b43_phy`, `struct ssb_sprom`, band selection via `b43_current_band`, `NL80211_BAND_2GHZ`/`NL80211_BAND_5GHZ`, and N-PHY state fields such as `phy.rev`, `phy.radio_rev`, and `phy.n`.
- Uses chip/platform constants such as `BCMA_CHIP_ID_BCM47162`, BCM43224 chip id/revision checks, and SPROM FEM fields.

## Integration Points

This file is the implementation behind the N-PHY table API declared in `tables_nphy.h`. Other N-PHY code can use the offset macros to read, patch, or bulk-upload PHY tables without duplicating register sequencing. N-PHY calibration and workaround code consumes the exported calibration arrays and selector helpers when programming gain, IQ/LO, PAPD, RF power, and RF control override state.

## Risks

- Table widths are encoded in the high nibble of the offset; using the wrong `B43_NTAB8/16/32` macro can silently write the wrong amount of data to hardware.
- Bulk accesses depend on device auto-increment behavior, and the BCM43224 rev1 workaround is table/chip specific.
- `b43_nphy_get_gain_ctl_workaround_ent` returns pointers to mutable static entries and then adjusts fields in place for SPROM and LNA cases, so repeated calls with different parameters can leave modified workaround values.
- Several selector functions return `NULL` after logging when an unsupported revision/band/radio combination is encountered; callers must handle missing calibration tables.
- Numeric table payloads are large and hardware-specific; off-by-one size changes or misplaced offsets can cause RF calibration failures that normal compile tests will not detect.

## Test/Build Signals

- Compile-time coverage comes from `BUILD_BUG_ON` size checks for the legacy N-PHY table arrays and the C compiler validating the exported array declarations against their definitions.
- Runtime warning/error signals include `B43_WARN_ON` for invalid offset types and unsupported table selections, plus `b43err` messages for unsupported antenna LUTs and missing TX gain/RF power tables.
- Meaningful validation requires building the b43 driver and exercising N-PHY initialization on representative PHY revisions, bands, radio revisions, and BCM43224 rev1 hardware because table correctness is hardware-observable rather than unit-test friendly.
