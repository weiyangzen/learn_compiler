# Research: sources/linux/drivers/net/wireless/broadcom/b43/radio_2056.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_ad3088c2bbd9_0001: lines 1-4003
- chunk_1d1a46be5365_0002: lines 4004-10305

## Synthesized Findings

### chunk_ad3088c2bbd9_0001 lines 1-4003

# Chunk Research: chunk_ad3088c2bbd9_0001

Source path: `sources/linux/drivers/net/wireless/broadcom/b43/radio_2056.c`
Line range: 1-4003

## Scope

This chunk is the opening data-table section of the Broadcom b43 2056 radio support file. It contains local table entry types, upload flag macros, revision-specific radio initialization tables, table aggregation macros, and the beginning of the first channel switch table.

The range is almost entirely static constant data. It does not include the later functions that choose tables by PHY/radio revision, upload init tables to hardware, or search channel table entries by frequency.

## APIs And Data Defined

- `struct b2056_inittab_entry` models one radio init register slot with a 5 GHz value, a 2.4 GHz value, and flags.
- `B2056_INITTAB_ENTRY_OK` marks valid designated entries; absent entries remain zeroed and are skipped later.
- `B2056_INITTAB_UPLOAD` marks entries uploaded by default; `NOUPLOAD` entries are only uploaded when callers request `ignore_uploadflag`.
- `UPLOAD` and `NOUPLOAD` are initializer shorthand macros for the `flags` field.
- `struct b2056_inittabs_pts` groups one SYN, TX, and RX init table plus lengths.
- Init table arrays are defined for `phy_rev3`, `phy_rev4`, `radio_rev5`, `radio_rev6`, `radio_rev7_9`, `radio_rev8`, and sparse `radio_rev11`. Each table family has SYN/TX/RX arrays keyed by `B2056_SYN_*`, `B2056_TX_*`, and `B2056_RX_*` register indexes from `radio_2056.h`.
- `INITTABSPTS(prefix)` creates grouped `struct b2056_inittabs_pts` constants for all seven table families using `ARRAY_SIZE`.
- `RADIOREGS3(...)` maps 37 channel-table radio bytes into fields of `struct b43_nphy_channeltab_entry_rev3`.
- `PHYREGS(...)` maps six PHY bandwidth/SFO fields into the embedded `phy_regs` struct.
- `b43_nphy_channeltab_phy_rev3[]` starts at line 3076. In this chunk it includes entries from 4920 MHz through 2437 MHz; the 2442 MHz entry begins immediately after the chunk.

The visible table values program broad hardware areas: SYN common/top-bias/RCCAL/PLL/logen blocks; TX IQ/LOFT/TSSI/internal PA/PAD/PGA/mixer/baseband/LPF blocks; RX RSSI/LNA/mixer/TIA/LPF/VGA blocks; and channel-specific PLL, logen, RX tune, TX boost, and PHY bandwidth values.

## Control Flow

There is no executable control flow in this chunk. Runtime control flow is implied by later consumers:

1. A later revision selector chooses one `b2056_inittabs_pts` group based on `dev->phy.rev` or `phy->radio_rev`.
2. Upload code iterates each SYN/TX/RX array by index. If `B2056_INITTAB_ENTRY_OK` is absent, the slot is skipped. If `B2056_INITTAB_UPLOAD` is set, or the caller requested `ignore_uploadflag`, the band-specific `.ghz5` or `.ghz2` value is written to `routing | index`.
3. Channel-switch code later selects a `b43_nphy_channeltab_entry_rev3` by frequency and writes the fields initialized by `RADIOREGS3` and `PHYREGS` to radio and PHY registers.

The arrays themselves rely on designated initializers as an address-to-value map. Sparse or missing entries are intentional only if later upload logic treats zero flags as invalid.

## State And Data Effects

This chunk defines immutable static data only. It has no local mutable state and performs no I/O.

The data affects device state when consumed later:

- Init table upload writes the same TX table to TX0 and TX1 and the same RX table to RX0 and RX1, while SYN is written without a TX/RX core routing prefix.
- `.ghz5` and `.ghz2` values are stored separately even though most visible entries are identical across bands.
- `UPLOAD` entries identify the subset normally programmed during radio init. `NOUPLOAD` values preserve defaults unless a caller requests a full upload.
- The channel table drives per-frequency PLL calibration, divider/filter/logen settings, RX LNA tuning, TX boost tuning for both radio cores, and six PHY bandwidth/SFO registers.

## Dependencies

- Direct includes in this chunk are `b43.h`, `radio_2056.h`, and `phy_common.h`.
- Register index macros such as `B2056_SYN_PLL_CP2`, `B2056_TX_PADA_IDAC`, `B2056_RX_LNAA2_IDAC`, routing prefixes such as `B2056_TX0` and `B2056_RX1`, and the public channel table type are defined in `radio_2056.h`.
- `struct b43_nphy_channeltab_entry_rev3` is declared in `radio_2056.h` with 37 radio byte fields plus `struct b43_phy_n_sfo_cfg phy_regs`.
- `ARRAY_SIZE`, `bool`, `u8`, `u16`, and `struct b43_wldev` come through kernel and b43 headers.
- Later in this same file, `b43_nphy_get_inittabs_rev3`, `b2056_upload_inittabs`, `b2056_upload_syn_pll_cp2`, and `b43_nphy_get_chantabent_rev3` consume the tables defined here.
- `phy_n.c` consumes channel table entries in radio 2056 setup paths, writing fields such as `radio_syn_pll_vcocal1`, `radio_rx0_lnaa_tune`, and `radio_tx*_boost_tune` to hardware.

## Risks And Invariants

- Numeric table fidelity is the main invariant. These values are hardware programming data; a wrong byte can silently misconfigure PLL, RX, TX, or PHY state.
- The designated initializer indexes must match `radio_2056.h`. Any renumbering or mismatch would redirect values to the wrong hardware register.
- `RADIOREGS3` argument order is an ABI between this file and `struct b43_nphy_channeltab_entry_rev3`; swapping arguments compiles but changes channel programming.
- `B2056_INITTAB_ENTRY_OK` gates upload. Forgetting `UPLOAD`/`NOUPLOAD` leaves an array slot zero-initialized and skipped, even if `.ghz5`/`.ghz2` would otherwise appear valid.
- Sparse `radio_rev11` tables intentionally define only upload-needed override entries. Consumers must tolerate short sparse arrays and zero-flag gaps.
- The chunk ends mid-channel-table. Local validation cannot prove the `b43_nphy_channeltab_phy_rev3[]` initializer is complete or that all 2.4 GHz channel rows are present.

## Unresolved Cross-Chunk References

- Lines after 4003 continue the `b43_nphy_channeltab_phy_rev3[]` entry for 2437 MHz and then add the remaining 2.4 GHz entries; the table closes after this chunk.
- Channel tables for `phy_rev4`, `radio_rev5`, `radio_rev6`, `radio_rev7_9`, `radio_rev8`, and `radio_rev11` begin after this chunk.
- The functions that select init tables by revision, upload entries with `b43_radio_write`, upload `B2056_SYN_PLL_CP2`, and find channel table entries by frequency are outside this chunk.
- The exact register-address semantics for all `B2056_*` constants are outside this source chunk in `radio_2056.h`.
- Higher-level call ordering, band selection, and radio setup decisions are outside this chunk, mainly in later portions of `radio_2056.c` and in `phy_n.c`.


### chunk_1d1a46be5365_0002 lines 4004-10305

# Chunk Research: chunk_1d1a46be5365_0002

Source: `sources/linux/drivers/net/wireless/broadcom/b43/radio_2056.c`
Line range: 4004-10305

## Scope

This chunk starts in the final 2.4 GHz entries of `b43_nphy_channeltab_phy_rev3[]`, then contains the complete rev4/radio-rev5/radio-rev6/radio-rev7_9/radio-rev8/radio-rev11 channel tables and the runtime helpers that select and upload 2056 radio data. The channel table definitions are generated through local `RADIOREGS3(...)` and `PHYREGS(...)` macros defined earlier in the same file.

## APIs

- `b2056_upload_inittabs(struct b43_wldev *dev, bool ghz5, bool ignore_uploadflag)` uploads the selected 2056 radio init tables for SYN, TX0, TX1, RX0, and RX1.
- `b2056_upload_syn_pll_cp2(struct b43_wldev *dev, bool ghz5)` writes only the selected init table's `B2056_SYN_PLL_CP2` value.
- `b43_nphy_get_chantabent_rev3(struct b43_wldev *dev, u16 freq)` returns a pointer to the matching `struct b43_nphy_channeltab_entry_rev3` for N-PHY rev 3-6 style 2056 channel setup, or `NULL` when the radio/PHY revision or frequency is unsupported.
- Internal-only `b43_nphy_get_inittabs_rev3(struct b43_wldev *dev)` maps `dev->phy.rev`/`dev->phy.radio_rev` to one of the earlier `struct b2056_inittabs_pts` bundles.
- Internal-only `b2056_upload_inittab(...)` iterates one init table and calls `b43_radio_write(dev, routing | i, value)` for entries that are valid and either flagged for upload or forced by `ignore_uploadflag`.

## Data Tables

- `b43_nphy_channeltab_phy_rev3[]`: chunk includes only the tail entries for 2442, 2447, 2452, 2457, 2462, 2467, 2472, and 2484 MHz; earlier entries are outside this chunk.
- `b43_nphy_channeltab_phy_rev4[]`: complete 124-entry table, from 4920 MHz through 5910 MHz and then 2.4 GHz channels 2412-2484 MHz.
- `b43_nphy_channeltab_radio_rev5[]`: complete 124-entry table for default PHY revisions with `radio_rev == 5`.
- `b43_nphy_channeltab_radio_rev6[]`: complete 124-entry table for default PHY revisions with `radio_rev == 6`.
- `b43_nphy_channeltab_radio_rev7_9[]`: complete 124-entry table shared by `radio_rev == 7` and `radio_rev == 9`.
- `b43_nphy_channeltab_radio_rev8[]`: complete 124-entry table for `radio_rev == 8`.
- `b43_nphy_channeltab_radio_rev11[]`: complete 124-entry table for `radio_rev == 11`.

Each table entry stores `.freq`, 37 radio-register byte values, and six PHY bandwidth/SFO values under `.phy_regs`. The public struct is declared in `radio_2056.h`; users such as `phy_n.c` write these fields during 2056 channel setup.

## Control Flow

`b43_nphy_get_inittabs_rev3()` first switches on `dev->phy.rev`. PHY rev 3 and 4 use PHY-specific init bundles. All other revisions fall through to `phy->radio_rev`, supporting radio revs 5, 6, 7/9, 8, and 11. Unsupported combinations return `NULL`.

`b2056_upload_inittabs()` calls that selector, warns and returns on `NULL`, then uploads the selected SYN table once and the TX/RX tables twice, routed to TX0/TX1 and RX0/RX1 respectively. The route constants are high address bits from `radio_2056.h`.

`b2056_upload_inittab()` is a straight linear loop over `length`. It skips entries without `B2056_INITTAB_ENTRY_OK`; for valid entries it writes only when `B2056_INITTAB_UPLOAD` is set unless `ignore_uploadflag` overrides that policy. The band flag chooses either `e->ghz5` or `e->ghz2`.

`b2056_upload_syn_pll_cp2()` repeats the init-table selection and writes exactly one SYN register, indexed by `B2056_SYN_PLL_CP2`.

`b43_nphy_get_chantabent_rev3()` selects a channel table using the same revision policy as the init-table selector: PHY rev 3 and 4 get PHY-specific tables; otherwise radio rev 5, 6, 7/9, 8, or 11 selects radio-specific tables. It then performs a linear search over `ARRAY_SIZE(selected_table)` and returns the first entry whose `.freq` equals the requested MHz frequency.

## State And Side Effects

- The channel tables are `static const`; this chunk does not mutate them.
- `b2056_upload_inittab()`, `b2056_upload_inittabs()`, and `b2056_upload_syn_pll_cp2()` have hardware side effects through `b43_radio_write()`.
- `b43_nphy_get_chantabent_rev3()` has no hardware side effect and returns a pointer into static storage.
- Unsupported revision paths use `B43_WARN_ON(1)` in upload helpers and in the channel-table selector's unsupported-radio default case.

## Dependencies

- Depends on earlier local definitions of `struct b2056_inittab_entry`, `struct b2056_inittabs_pts`, `B2056_INITTAB_ENTRY_OK`, `B2056_INITTAB_UPLOAD`, `INITTABSPTS`, `RADIOREGS3`, `PHYREGS`, and the init table bundles named `b2056_inittab_*`.
- Depends on `radio_2056.h` for `B2056_SYN`, `B2056_TX0`, `B2056_TX1`, `B2056_RX0`, `B2056_RX1`, `B2056_SYN_PLL_CP2`, `struct b43_nphy_channeltab_entry_rev3`, and exported prototypes.
- Depends on common driver types and helpers from included headers: `struct b43_wldev`, `struct b43_phy`, `ARRAY_SIZE`, `B43_WARN_ON`, and `b43_radio_write`.
- Visible callers in this tree include N-PHY setup code in `phy_n.c`: channel setup calls `b43_nphy_get_chantabent_rev3()` for PHY revs 3-6, radio setup uploads the returned channel entry fields, and setup also calls `b2056_upload_syn_pll_cp2()`.

## Risks

- The large literal channel tables are fragile: each `RADIOREGS3` call must preserve the exact 37-argument ordering expected by the macro and struct layout. A shifted or missing value would silently configure the wrong register field.
- `b2056_upload_syn_pll_cp2()` indexes `pts->syn[B2056_SYN_PLL_CP2]` without checking `syn_length`; correctness depends on every selected SYN init table being large enough and aligned to the header register constants.
- `b2056_upload_inittab()` constructs addresses as `routing | i`; this assumes table indices are low register offsets and that routing constants do not overlap with those offsets.
- Revision routing is duplicated between `b43_nphy_get_inittabs_rev3()` and `b43_nphy_get_chantabent_rev3()`. A future radio revision must update both paths consistently.
- Channel lookup is linear over 124 entries. That is likely acceptable for channel changes, but there is no validation for duplicate frequencies; first match wins.
- `b43_nphy_get_chantabent_rev3()` warns only for unsupported radio revisions in the default PHY-revision path. A supported revision with an unsupported frequency returns `NULL` silently and relies on caller error handling.

## Unresolved Cross-Chunk References

- The full `b43_nphy_channeltab_phy_rev3[]` table starts before this range, so this chunk cannot independently validate all rev3 entries or the table's beginning.
- Init table contents and `INITTABSPTS(...)` bundle construction are defined earlier; this chunk only consumes those bundles.
- The semantics of each radio field value come from hardware documentation and caller code outside this chunk. This chunk can identify field routing but not prove the literal calibration values are correct.
- Caller-side behavior after `NULL` from `b43_nphy_get_chantabent_rev3()` is outside the chunk except for visible references found in `phy_n.c`.

