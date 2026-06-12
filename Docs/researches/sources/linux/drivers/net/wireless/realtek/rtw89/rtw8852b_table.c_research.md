# Research: sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852b_table.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_be7a0fb75ede_0001: lines 1-8072
- chunk_be81729ea876_0002: lines 8073-16050
- chunk_431dc4acd8ae_0003: lines 16051-22927

## Synthesized Findings

### chunk_be7a0fb75ede_0001 lines 1-8072

# Chunk Research: chunk_be7a0fb75ede_0001

Source path: `sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852b_table.c`  
Line range: 1-8072

## Scope And Role

This chunk is the opening portion of the Realtek `rtw89` RTL8852B PHY table source. It contains only table data, no executable functions. The data is compiled into static `struct rtw89_reg2_def` arrays that the common rtw89 PHY initialization code later walks to program baseband and RF registers for the RTL8852B chip.

The chunk includes:

- File prologue and includes for `phy.h`, `reg.h`, and `rtw8852b_table.h`.
- The complete `rtw89_8852b_phy_bb_regs[]` baseband register table, lines 9-1023.
- The complete `rtw89_8852b_phy_bb_reg_gain[]` BB gain/offset table, lines 1025-1092.
- The complete `rtw89_8852b_phy_radioa_regs[]` RF path A table, lines 1094-7134.
- The beginning of `rtw89_8852b_phy_radiob_regs[]`, lines 7136-8072 in this chunk, with the array continuing beyond the chunk boundary.

The public wrapper objects for these arrays are not in this chunk; they are defined near the end of the same file. In the visible later context, `rtw89_8852b_phy_bb_table`, `rtw89_8852b_phy_bb_gain_table`, `rtw89_8852b_phy_radioa_table`, and `rtw89_8852b_phy_radiob_table` reference the arrays declared here.

## APIs And Data Exposed

The chunk directly declares internal static arrays:

- `static const struct rtw89_reg2_def rtw89_8852b_phy_bb_regs[]`
  - Each row is `{ addr, data }`.
  - Used as ordinary BB CR writes through `rtw89_phy_config_bb_reg()`.
  - Contains a large flat sequence of BB register addresses such as `0x4000`-style PHY offsets, path-paired ranges, and late writes to addresses such as `0x0f0`, `0x0f4`, and `0x0f8`.

- `static const struct rtw89_reg2_def rtw89_8852b_phy_bb_reg_gain[]`
  - Encodes BB gain metadata in the `addr` field, not plain MMIO offsets.
  - The parser treats the `addr` as `union rtw89_phy_bb_gain_arg`, with packed fields for type/rx subchannel, path, gain band, and config type.
  - The data populates AX-generation gain-error, replacement-offset, bypass, and OP1dB tables in `rtwdev->efuse`.

- `static const struct rtw89_reg2_def rtw89_8852b_phy_radioa_regs[]`
  - A complete RF path A initialization stream.
  - Starts with 12 headline rows whose top address nibble is `0xf`; these define selectable RFE/CV cases for `rtw89_phy_sel_headline()`.
  - After the headline rows, rows are interpreted by the generic conditional PHY table walker and then written with RF path A semantics.

- `static const struct rtw89_reg2_def rtw89_8852b_phy_radiob_regs[]`
  - Starts RF path B with the same style of 12 headline rows as path A.
  - The visible portion includes initial direct RF register programming and the beginning of large conditional sections.
  - The array is not closed in this chunk; later chunks must complete it before the exported wrapper can compute `ARRAY_SIZE()`.

The arrays become externally reachable through declarations in `rtw8852b_table.h` and through `rtw8852b.c`, where RTL8852B chip info assigns:

- `.bb_table = &rtw89_8852b_phy_bb_table`
- `.bb_gain_table = &rtw89_8852b_phy_bb_gain_table`
- `.rf_table = { &rtw89_8852b_phy_radioa_table, &rtw89_8852b_phy_radiob_table }`

## Control Flow

There is no local control flow in this chunk, but the data drives control flow in `phy.c`.

For BB initialization:

1. `rtw89_phy_init_bb_reg()` selects `chip->bb_table`, or a firmware element override if present.
2. It calls `rtw89_phy_init_reg()` with `rtw89_phy_config_bb_reg`.
3. The table walker scans optional headline entries. The BB table in this chunk starts with a normal register row, not a `0xf...` headline row, so the whole table is applied unconditionally.
4. `rtw89_phy_config_bb_reg()` writes each row with `rtw89_phy_write32()`, adding the PHY0/PHY1 offset when DBCC initialization repeats the table for PHY1.
5. After BB writes, `rtw89_phy_init_bb_reg()` initializes TX power units, applies `bb_gain_table` through the chip generation's `config_bb_gain`, then resets BB.

For BB gain initialization:

1. `rtw89_phy_init_bb_reg()` selects `chip->bb_gain_table`.
2. For RTL8852B, the AX PHY generation uses `rtw89_phy_config_bb_gain_ax`.
3. The gain parser decodes each `addr` into packed fields:
   - `cfg_type == 0`: gain-error values.
   - `cfg_type == 1`: replacement offsets for bandwidth/subchannel combinations.
   - `cfg_type == 2`: gain bypass controls.
   - `cfg_type == 3`: LNA/TIA OP1dB tables.
   - `cfg_type == 4`: eFEM/RFE-type-specific handling; ignored unless `efuse->rfe_type >= 50`, then currently warns through the default path.
4. Unlike BB CR rows, these rows primarily mutate driver-side calibration state rather than directly writing one register per row.

For RF initialization:

1. `rtw89_phy_init_rf_reg()` iterates RF paths from `RF_PATH_A` up to `chip->rf_path_num`.
2. It selects `chip->rf_table[path]`, or a firmware element override if present.
3. The visible later wrapper gives path A and path B `.config = rtw89_phy_config_rf_reg_v1`.
4. `rtw89_phy_init_reg()` first scans headline rows whose high nibble is `0xf`.
5. It selects one headline by matching the device's `efuse.rfe_type` and hardware CV, falling back to RFE match with don't-care CV, then max CV for matching RFE, then max CV for don't-care RFE.
6. The remaining rows are interpreted as a small branch language:
   - Top nibble `0x8`: branch-if target.
   - Top nibble `0x9`: branch-elif target.
   - Top nibble `0xa`: else.
   - Top nibble `0xb`: branch end.
   - Top nibble `0x4`: conditional check against the selected headline target.
   - Other rows: real configuration rows, emitted only while the current branch is matched.
7. `rtw89_phy_config_rf_reg_v1()` writes real rows with `rtw89_write_rf(rtwdev, rf_path, reg->addr, RFREG_MASK, reg->data)`. Rows with `addr >= 0x100` are also stored into the RF register H2C batch structure for firmware-side RF config submission.

The compact RF conditional idiom is visible throughout the path A table and the beginning of path B. For example, `0x80010000` or `0x90020000` rows open branch alternatives, `0x40000000` rows perform the match check, and subsequent normal RF address rows such as `0x03f` are the values conditionally applied.

## State And Invariants

Persistent state affected by this chunk is mostly hardware state and initialization metadata:

- BB register state for RTL8852B PHY common blocks and per-path duplicated regions.
- Driver-side BB gain calibration fields in `rtwdev->efuse`, including gain errors, replacement offsets, bypass settings, and OP1dB gain tables.
- RF path A state across low RF register addresses and high virtual/extended addresses.
- RF path B state starts here but is incomplete at line 8072.
- RF H2C staging data for RF rows with addresses at or above `0x100`, populated while RF tables are applied.

Important invariants:

- The row order is significant. These are initialization scripts, not unordered maps; repeated writes to the same address intentionally overwrite or select banks/pages.
- BB table rows in this chunk rely on the AX PHY base offset (`rtw89_phy_gen_ax.cr_base = 0x10000`) when written through `rtw89_phy_write32()`.
- RF table rows rely on `.rf_path` from the later wrapper object, not from the raw array. Path A and path B contain similar-looking data but are written to different RF paths.
- RF headline rows must precede all non-headline rows. `rtw89_phy_sel_headline()` stops scanning at the first row whose high nibble is not `0xf`.
- Branch-control rows depend on the top address nibble. A data row whose address accidentally begins with `0x8`, `0x9`, `0xa`, `0xb`, or `0x4` would be interpreted as control flow by `rtw89_phy_init_reg()`, not as a direct RF write.
- `rtw89_phy_config_rf_reg_v1()` does not implement the old delay sentinels `0xf9`-`0xfe`; this table format depends on v1 RF semantics and conditional flow rows, not on delay rows.

## Dependencies

Direct local includes:

- `phy.h`
  - Defines PHY table condition/headline helpers such as `get_phy_headline()`, `get_phy_target()`, `get_phy_cond()`, and branch constants.
  - Declares `rtw89_phy_config_rf_reg_v1()`, `rtw89_phy_init_bb_reg()`, and `rtw89_phy_init_rf_reg()`.
  - Provides the AX PHY generation hooks that include `config_bb_gain`.

- `reg.h`
  - Supplies register definitions used elsewhere in this translation unit. This chunk itself mostly uses numeric register addresses.

- `rtw8852b_table.h`
  - Declares the public RTL8852B table wrapper objects defined later in the same file.

Important type/function dependencies outside this chunk:

- `struct rtw89_reg2_def` in `core.h`, with `u32 addr` and `u32 data`.
- `struct rtw89_phy_table` in `core.h`, which wraps these arrays with element counts, RF path, and optional config callback.
- `rtw89_phy_init_reg()` in `phy.c`, the generic table walker for headline selection and conditional branch execution.
- `rtw89_phy_config_bb_reg()` in `phy.c`, the direct BB register writer.
- `rtw89_phy_config_bb_gain_ax()` in `phy.c`, the AX-generation BB gain parser used by RTL8852B.
- `rtw89_phy_config_rf_reg_v1()` in `phy.c`, the RF writer for the later path A/path B wrappers.
- `rtw8852b.c`, which attaches the wrapper tables to RTL8852B chip info.
- Firmware element loading in `fw.c`, which can replace built-in BB, BB gain, or RF tables with firmware-provided table elements. The built-in arrays here are the fallback/default tables.

## Risks And Edge Cases

- The file is generated-style calibration data with little semantic naming. A one-value edit can alter RF/BB behavior without any compile-time indication beyond type correctness.
- The RF path B table is split by the chunk boundary. A reviewer cannot validate path B balance, final branch termination, or array closure from this chunk alone.
- The RF conditional language is encoded in numeric address high nibbles. Misplacing an `0x40000000` check row, `0xa...` else row, or `0xb...` end row can silently skip or over-apply many RF writes for specific RFE/CV variants.
- The path A and path B tables start similarly but are not guaranteed to be identical. Copying edits between them without checking path-specific values risks breaking one RF chain.
- BB gain rows use packed addresses as metadata. Treating them as ordinary registers would be wrong; conversely, changing field packing in `union rtw89_phy_bb_gain_arg` would reinterpret every row in `rtw89_8852b_phy_bb_reg_gain[]`.
- `rtw89_phy_config_bb_gain_ax()` bounds-checks gain band and path, so malformed rows may be dropped rather than written. That avoids memory corruption but may leave calibration incomplete with minimal local evidence.
- RF v1 rows with `addr >= 0x100` are written and also stored for firmware H2C batching. If the table contains conditional high-address rows, their firmware-side effects depend on the same branch selection as direct RF programming.
- `rtw89_phy_init_reg()` returns early with a warning if an `else` is reached before any branch target matched. Malformed RF conditional groups can abort the rest of a path's table.
- The BB table is unconditional; there is no RFE/CV gating in lines 9-1023. Any values that should vary by package or cut must be handled in later RF/BB gain tables or elsewhere.

## Unresolved Cross-Chunk References

- `rtw89_8852b_phy_radiob_regs[]` continues past line 8072 and is not closed in this chunk. Later chunks must describe the remainder of path B and whether its branch groups close correctly.
- The public wrapper objects for all arrays in this chunk are outside the chunk near the file tail. The visible later context shows wrappers, but their exact line-range ownership belongs to another chunk.
- `rtw89_8852b_phy_nctl_regs[]`, TX power-by-rate data, TX power tracking tables, transmit shape limits, regulatory power limits, and `rtw89_8852b_dflt_parms` are later in the same file and not part of this chunk.
- Detailed meaning of most numeric BB/RF addresses is not recoverable from this chunk alone; it depends on Realtek hardware documentation and common rtw89 register definitions.
- Runtime sequencing relative to MAC/firmware initialization, RFK calibration, TSSI tables, and channel switching lives in other RTL8852B source files such as `rtw8852b.c`, `rtw8852b_common.c`, and RFK table sources.


### chunk_be81729ea876_0002 lines 8073-16050

# Chunk Research: chunk_be81729ea876_0002

Source path: `sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852b_table.c`
Line range: 8073-16050

## Scope

This chunk is a middle slice of the Realtek RTW89 RTL8852B generated/static PHY and power table file. It starts inside `rtw89_8852b_phy_radiob_regs`, contains the end of that RF path-B register table, then contains the full `rtw89_8852b_phy_nctl_regs` table, the full TX power by-rate table, the complete visible TX power tracking swing-index tables, TX shape limit tables, and the beginning of `rtw89_8852b_txpwr_lmt_2g`.

The range is almost entirely declarative data. There are no functions or local executable statements in this chunk, but the data is consumed by PHY initialization, RF register programming, TSSI tracking, by-rate TX power loading, and regulatory power limit selection elsewhere in the driver.

## APIs And Data Defined

- `rtw89_8852b_phy_radiob_regs[]` is already open when this chunk begins. The visible portion is a large `struct rtw89_reg2_def` array of RF path-B address/data pairs and conditional table control entries. It closes at line 13249.
- `rtw89_8852b_phy_nctl_regs[]` is fully visible from lines 13251-14572. It is another `struct rtw89_reg2_def` array, but its addresses are normal NCTL/BB-style register offsets around `0x8000`-`0x8cb4`, rather than RF register addresses.
- `rtw89_8852b_txpwr_byrate[]` is fully visible from lines 14574-14599. Each `struct rtw89_txpwr_byrate_cfg` row encodes band, NSS, rate section, starting rate index, byte count, and packed power data.
- `_txpwr_track_delta_swingidx_*` arrays are fully visible from lines 14601-14667. They provide signed 30-step thermal compensation curves for 5 GHz path/B and path/A variants, 2 GHz OFDM variants, and 2 GHz CCK variants.
- `rtw89_8852b_tx_shape_lmt` is fully visible from lines 14670-14708. It is indexed as `[RTW89_BAND_NUM][RTW89_RS_TX_SHAPE_NUM][RTW89_REGD_NUM]`.
- `rtw89_8852b_tx_shape_lmt_ru` is fully visible from lines 14710-14736. It is indexed as `[RTW89_BAND_NUM][RTW89_REGD_NUM]`.
- `rtw89_8852b_txpwr_lmt_2g` starts at line 14739 and continues beyond this chunk. The visible portion covers the declaration and early designated initializers for `[RTW89_2G_BW_NUM][RTW89_NTX_NUM][RTW89_RS_LMT_NUM][RTW89_BF_NUM][RTW89_REGD_NUM][RTW89_2G_CH_NUM]`.

The visible regulatory constants in the 2 GHz limit subsection include `RTW89_WW`, `RTW89_FCC`, `RTW89_ETSI`, `RTW89_MKK`, `RTW89_IC`, `RTW89_KCC`, `RTW89_ACMA`, `RTW89_CHILE`, `RTW89_UKRAINE`, `RTW89_MEXICO`, `RTW89_CN`, `RTW89_QATAR`, and `RTW89_UK`.

## Control Flow

This chunk contains no direct runtime branches, loops, or calls, but several encoded table values drive control flow in consumers:

- RF and NCTL arrays are wrapped later in `struct rtw89_phy_table` objects. `rtw89_8852b_phy_radiob_table` uses `RF_PATH_B` and `rtw89_phy_config_rf_reg_v1`; `rtw89_8852b_phy_nctl_table` uses the generic BB/NCTL initialization path.
- `rtw89_phy_init_reg()` walks `struct rtw89_phy_table` arrays, first selecting a matching headline by RFE/CV metadata, then interpreting branch/check/end opcodes embedded in the high bits of `reg->addr`. Entries that do not decode as control conditions are passed to the table's config callback.
- The visible RF-B table includes many high-bit pseudo-addresses such as `0x80010000`, `0x900...`, `0xA0000000`, `0xB0000000`, and `0x40000000`. These are not ordinary RF addresses in the table walker; they are condition/control markers used by the PHY package interpreter.
- RF writes for the path-B table go through `rtw89_phy_config_rf_reg_v1()`, which writes `reg->addr` and `reg->data` with `RFREG_MASK` and skips firmware RF-register storage for addresses below `0x100`.
- The by-rate table is consumed by `rtw89_phy_load_txpwr_byrate()`, which iterates rows, unpacks `cfg->data` one byte at a time for `cfg->len` bytes, and writes signed raw by-rate power values into `rtwdev->byr[cfg->band][0]` at `cfg->shf + i`.
- The thermal swing-index arrays are referenced later by `rtw89_8852b_trk_cfg` and consumed by TSSI/RFK code. Those consumers assume `DELTA_SWINGIDX_SIZE == 30` for the fixed-length 5 GHz tables and clamp to the final entry when the requested thermal delta exceeds the table.
- The TX shape and TX power limit tables are referenced later by `rtw89_8852b_dflt_parms`. Runtime regulatory/channel/power code indexes them rather than iterating sequentially through this source order.

## State And Data Effects

- The chunk itself defines static constant data and has no mutable state.
- RF-B table entries configure RTL8852B RF path-B state during PHY/RF initialization: synthesizer, gain, calibration, channel-dependent, and RFE/CV-dependent register values are encoded as address/data pairs.
- NCTL entries configure baseband/NCTL state through register writes in the `0x8000` range. The visible pattern includes bulk NCTL program values and final toggles around `0x8080`/`0x8088`.
- By-rate rows initialize per-band raw TX power offsets for CCK/OFDM/MCS/HEDCM/OFFSET-style rate sections. Packed words such as `0x50505050`, `0x484c5050`, and `0x34383c40` become byte-sized entries after unpacking.
- Thermal tracking arrays define compensation deltas for path A/path B and positive/negative temperature movement. Some 2 GHz negative tables contain zero or negative values, while positive tables increase gradually; these values directly affect generated TSSI compensation tables.
- TX shape limit tables encode regulatory shaping limits. For visible rows, FCC/IC/MEXICO are commonly assigned nonzero shape indexes, while many other regulatory domains stay at zero.
- The visible 2 GHz TX power limit entries populate per-channel limits for world-wide defaults and early regulatory-domain-specific limits. Values such as `127` appear as sentinel/high-limit style entries in some channel/regulatory combinations, while normal limits are small signed `s8` values stored as quarter-dBm-style driver units by convention.

## Dependencies

- This file includes `phy.h`, `reg.h`, and `rtw8852b_table.h`. The relevant local types are `struct rtw89_reg2_def`, `struct rtw89_phy_table`, `struct rtw89_txpwr_byrate_cfg`, `struct rtw89_txpwr_track_cfg`, and `struct rtw89_rfe_parms`.
- `RTW89_*` dimension and enum constants come primarily from `core.h` and `phy.h`, including `DELTA_SWINGIDX_SIZE`, `RTW89_BAND_NUM`, `RTW89_REGD_NUM`, `RTW89_2G_BW_NUM`, `RTW89_NTX_NUM`, `RTW89_RS_LMT_NUM`, `RTW89_BF_NUM`, and `RTW89_2G_CH_NUM`.
- PHY table walking and register writes are implemented in `sources/linux/drivers/net/wireless/realtek/rtw89/phy.c`, especially `rtw89_phy_init_reg()`, `rtw89_phy_config_rf_reg_v1()`, and `rtw89_phy_load_txpwr_byrate()`.
- Temperature compensation consumers are in `phy.c` generic TSSI support and chip-specific RFK code such as `sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852b_rfk.c`.
- The exported table objects at the end of this file, outside this chunk, connect the chunk data to the chip descriptor: `rtw89_8852b_phy_radiob_table`, `rtw89_8852b_phy_nctl_table`, `rtw89_8852b_trk_cfg`, and `rtw89_8852b_dflt_parms`.
- Regulatory-domain meanings depend on `regd.c` and the `RTW89_REGD_NUM` enum ordering. A designated initializer uses the enum value directly, so changing enum order or count affects this table's shape.

## Risks And Invariants

- The RF-B table must remain ordered. It contains selector writes and conditional package markers interleaved with data writes; reordering a visually repetitive block can program the wrong RF page/channel/RFE branch.
- Chunk-local parsing cannot treat every high address as a real hardware register. Some values are branch/headline/check markers interpreted by `rtw89_phy_init_reg()`.
- `rtw89_8852b_phy_radiob_regs[]` begins before this chunk. The first visible line is an array element, not a declaration, so a standalone syntax or completeness check on this chunk will fail unless it accounts for the previous chunk.
- `rtw89_8852b_txpwr_lmt_2g` continues after this chunk. The final visible line stops mid regulatory/channel sequence at `[0][0][2][0][RTW89_FCC][11] = 54,`; later channels and subsequent dimensions are outside the range.
- The by-rate packed data depends on `len` not exceeding the number of meaningful bytes in `data`, and on `shf + len` staying within the selected rate-section storage. The compiler checks only the struct fields, not semantic bounds.
- The swing-index tables must match `DELTA_SWINGIDX_SIZE`. The 5 GHz arrays declare that size explicitly, while the 2 GHz arrays are plain `s8[]` pointers later assigned into `rtw89_8852b_trk_cfg`; consumers still index them as 30-step tables.
- Designated initializers in the TX power limit tables intentionally leave many combinations as zero. A zero may mean a real limit for some bands/channels or simply an unspecified table cell depending on the consuming policy, so missing initializer detection needs domain knowledge.
- The regulatory power limit values are compliance-sensitive. A one-cell error can affect allowed TX power for a specific bandwidth, antenna count, rate section, beamforming mode, regulatory domain, and channel.
- `127` values in `s8` limit tables are likely sentinel/high-cap values in this driver convention. Treating them as ordinary dBm-like limits during conversion or validation would be misleading.

## Unresolved Cross-Chunk References

- The declaration and first part of `rtw89_8852b_phy_radiob_regs[]` are before line 8073. This chunk cannot fully identify the RF-B table's initial headline entries or early path-B register setup.
- The exported `struct rtw89_phy_table`, `struct rtw89_txpwr_track_cfg`, and `struct rtw89_rfe_parms` objects that publish these static arrays are near lines 22859-22927, outside this chunk.
- The remainder of `rtw89_8852b_txpwr_lmt_2g` after line 16050 is outside this chunk, including completion of the current FCC channel block and all later 2 GHz limit combinations.
- The 5 GHz TX power limit table, 2 GHz/5 GHz RU limit tables, and the close of `rtw89_8852b_dflt_parms` are outside this chunk, so the full default power policy cannot be reconstructed from this slice alone.
- Exact semantic names for numeric RF register addresses such as `0x03F`, `0x1003F`, and `0x10033` require RF register definitions or vendor table documentation not visible in this chunk.
- The firmware override path can replace some static tables through `rtwdev->fw.elm_info`; whether this static data is used at runtime depends on firmware-provided table availability outside this source slice.


### chunk_431dc4acd8ae_0003 lines 16051-22927

# Chunk Research: chunk_431dc4acd8ae_0003

Source: `sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852b_table.c`
Line range: 16051-22927

## Scope

This chunk covers the tail of the RTL8852B 2 GHz transmit-power limit table, the complete 5 GHz transmit-power limit table, the complete 2 GHz and 5 GHz RU transmit-power limit tables, and the final exported table descriptor objects for PHY register loading, transmit-power tracking, and default RFE power parameters. The chunk is almost entirely static data; the only executable behavior visible here is through function pointers embedded in descriptors.

## APIs And Exported Data

- `rtw89_8852b_txpwr_lmt_2g` is a file-local `s8` multidimensional table declared before this chunk and closed at line 16926. The visible portion assigns regulatory/channel power limits for 2 GHz combinations indexed as bandwidth, number of TX paths, rate section, beamforming state, regulatory domain, and 2 GHz channel index.
- `rtw89_8852b_txpwr_lmt_5g` is a file-local `s8` table at lines 16929-19571, indexed as bandwidth, TX path count, rate section, beamforming state, regulatory domain, and 5 GHz channel index.
- `rtw89_8852b_txpwr_lmt_ru_2g` is a file-local `s8` table at lines 19573-20668, indexed as RU type, TX path count, regulatory domain, and 2 GHz channel index.
- `rtw89_8852b_txpwr_lmt_ru_5g` is a file-local `s8` table at lines 20670-22857, indexed as RU type, TX path count, regulatory domain, and 5 GHz channel index.
- `rtw89_8852b_phy_bb_table`, `rtw89_8852b_phy_bb_gain_table`, `rtw89_8852b_phy_radioa_table`, `rtw89_8852b_phy_radiob_table`, and `rtw89_8852b_phy_nctl_table` are externally visible `struct rtw89_phy_table` descriptors at lines 22859-22889. They expose earlier static register arrays and their `ARRAY_SIZE()` counts to chip setup code.
- `rtw89_8852b_byr_table` is a file-local `struct rtw89_txpwr_table` descriptor at lines 22891-22896. It wraps the earlier `rtw89_8852b_txpwr_byrate` table and uses `rtw89_phy_load_txpwr_byrate` as its loader callback.
- `rtw89_8852b_trk_cfg` is an externally visible `struct rtw89_txpwr_track_cfg` at lines 22898-22911. It points to earlier static delta-swing index arrays for 2 GHz, 5 GHz, CCK, path A, path B, positive thermal delta, and negative thermal delta cases.
- `rtw89_8852b_dflt_parms` is an externally visible `struct rtw89_rfe_parms` at lines 22913-22927. It connects by-rate power, 2 GHz/5 GHz legacy power limits, 2 GHz/5 GHz RU power limits, and transmit-shape limits into the generic RFE power-parameter interface.

These external symbols are declared in `rtw8852b_table.h` and selected by `rtw8852b.c` chip metadata through `.bb_table`, `.bb_gain_table`, `.rf_table`, `.nctl_table`, and `.dflt_parms`.

## Control Flow

There are no functions, branches, or loops implemented directly in this chunk. Runtime control flow is data-driven through generic RTW89 subsystems:

- During PHY initialization, `rtw89_phy_init_bb_reg()`, `rtw89_phy_init_rf_reg()`, and RF NCTL initialization select these `struct rtw89_phy_table` descriptors from chip metadata unless firmware element overrides are present. Generic register initialization then iterates `table->regs` for `table->n_regs`, honors PHY headline conditions, and applies the descriptor's RF path and config callback.
- The radio A and radio B table descriptors set `.config = rtw89_phy_config_rf_reg_v1`, so RF register entries use the RF-specific config path. BB, BB gain, and NCTL descriptors leave `.config` unset here because their callers provide the appropriate generic BB/gain configuration callback.
- Transmit-power by-rate initialization uses `rtw89_8852b_dflt_parms.byr_tbl`. The wrapped loader function iterates the earlier by-rate config entries and writes decoded byte fields into `rtwdev->byr`.
- `rtw89_phy_read_txpwr_limit()` reads `.rule_2ghz.lmt` or `.rule_5ghz.lmt` using the same index order defined by these arrays: `bw`, `ntx`, `rs`, `bf`, `regd`, `ch_idx`. If a regulatory-domain-specific value is zero, the generic reader falls back to `RTW89_WW` for that channel.
- `rtw89_phy_read_txpwr_limit_ru()` reads `.lmt_ru` using `ru`, `ntx`, `regd`, and `ch_idx`, again falling back to world-wide (`RTW89_WW`) entries when a selected regulatory value is zero.
- RFK/TSSI thermal tracking code consumes `rtw89_8852b_trk_cfg` by selecting path-specific delta-swing arrays based on subband and RF path.

## State And Data Semantics

All data in this chunk is `const` and read-only after load. It contributes to driver state indirectly by seeding register writes, by-rate power tables, power-limit calculations, and thermal compensation decisions.

The table dimensions rely on constants from `core.h`: 14 2 GHz channel indices, 53 5 GHz channel indices, 2 TX path-count states, 2 beamforming states, regulatory domains such as `RTW89_WW`, `RTW89_FCC`, `RTW89_ETSI`, `RTW89_MKK`, `RTW89_IC`, `RTW89_KCC`, `RTW89_ACMA`, `RTW89_CHILE`, `RTW89_UKRAINE`, `RTW89_MEXICO`, `RTW89_CN`, `RTW89_QATAR`, and `RTW89_UK`, and RU types `RTW89_RU26` through `RTW89_RU106_26`.

The visible data uses designated initializers rather than dense positional lists. Unspecified elements are zero-initialized by C. In the generic power readers, zero can be meaningful as a missing domain-specific entry because it triggers fallback to the `RTW89_WW` value. The value `127` appears widely in this chunk and should be treated as a table sentinel or encoded limit value according to the generic RTW89 power-limit interpretation, not as an ordinary low transmit-power value. The visible 2 GHz tail has values from 34 to 127, the complete 5 GHz limit table has values from 4 to 127, the 2 GHz RU table has values from 0 to 127, and the 5 GHz RU table has values from 1 to 127.

## Dependencies

- Includes and type definitions come from earlier file context and headers: `phy.h`, `reg.h`, `rtw8852b_table.h`, and `core.h`.
- PHY table descriptors depend on earlier arrays outside this chunk: `rtw89_8852b_phy_bb_regs`, `rtw89_8852b_phy_bb_reg_gain`, `rtw89_8852b_phy_radioa_regs`, `rtw89_8852b_phy_radiob_regs`, and `rtw89_8852b_phy_nctl_regs`.
- The by-rate descriptor depends on earlier `rtw89_8852b_txpwr_byrate` data and the generic `rtw89_phy_load_txpwr_byrate()` loader.
- The thermal tracking descriptor depends on earlier `_txpwr_track_delta_swingidx_*` arrays.
- `rtw89_8852b_dflt_parms` depends on `rtw89_8852b_tx_shape_lmt` and `rtw89_8852b_tx_shape_lmt_ru`, which are defined before this chunk, plus the four power-limit tables visible or partially visible here.
- Runtime consumers include generic PHY initialization in `phy.c`, chip metadata in `rtw8852b.c`, firmware element override/patching paths in `fw.c`, and RTL8852B RF calibration/thermal tracking in `rtw8852b_rfk.c`.

## Risks

- The large designated-initializer tables are regulatory and hardware calibration data. A single index typo can silently affect one country, channel, RU, beamforming, or TX-path combination.
- The array dimensions must stay exactly aligned with enum ordering in `core.h`. The regulatory enum explicitly warns not to insert or reorder values in the middle; this chunk's designated initializers depend on that stability.
- Zero-initialized holes are semantically risky because generic readers may treat zero as "try world-wide fallback." Accidental omission may therefore look valid at compile time while changing runtime limits.
- `127` appears frequently and likely represents a special or permissive encoded limit. Any downstream code that treats these `s8` values as plain dBm without understanding RTW89 encoding could misinterpret the table.
- `rtw89_8852b_dflt_parms` leaves 6 GHz and differentiated-antenna (`rule_da_*`) fields unset. That is consistent with an RTL8852B 2 GHz/5 GHz default configuration, but any future generic code must continue to handle null/zero rule pointers when the chip lacks those features.
- The descriptor objects expose earlier static arrays by pointer. If earlier chunks change array names, element types, or dimensions, the final descriptors here will either fail to compile or, worse, compile with mismatched semantic expectations if only values change.

## Unresolved Cross-Chunk References

- The start of `rtw89_8852b_txpwr_lmt_2g` is outside this chunk at lines 14738-16050, so this report only covers its later regulatory/channel assignments and closure.
- The meanings of by-rate entries, transmit-shape tables, and delta-swing arrays are defined before line 16051 and are only referenced by descriptors in this chunk.
- Register-table contents for BB, BB gain, RF path A, RF path B, and NCTL are all defined before this chunk. This chunk only publishes descriptors that point at them.
- The precise semantic interpretation of `127`, scaling factors, SAR clamping, and final transmit-power unit conversion is in generic RTW89 PHY/FW code and chip metadata outside this file chunk.

