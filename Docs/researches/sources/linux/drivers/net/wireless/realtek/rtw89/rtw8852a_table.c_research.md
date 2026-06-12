# Research: sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852a_table.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_8c9f9bf06c96_0001: lines 1-8206
- chunk_cf0336278750_0002: lines 8207-15452
- chunk_d110ab69df78_0003: lines 15453-22870
- chunk_57267244995c_0004: lines 22871-30641
- chunk_7c32c66df5bd_0005: lines 30642-37911
- chunk_a84e04166235_0006: lines 37912-45617
- chunk_98cf7e50888d_0007: lines 45618-51011

## Synthesized Findings

### chunk_8c9f9bf06c96_0001 lines 1-8206

# Chunk Research: chunk_8c9f9bf06c96_0001

Source path: `sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852a_table.c`
Line range: 1-8206

## Scope

This chunk is the opening slice of the Realtek RTW89 RTL8852A PHY table source. It includes the file license and includes, then defines all of `rtw89_8852a_phy_bb_regs[]` and the first part of `rtw89_8852a_phy_radioa_regs[]`.

The content is data-only C: no functions are defined here. The arrays are static `struct rtw89_reg2_def` register/data scripts consumed later through exported `struct rtw89_phy_table` wrappers near the end of the full source file. In this requested range the visible table payload has 10,748 `{ addr, data }` entry literals: 1,267 in the complete BB table and 9,481 in the visible RF path-A prefix.

## APIs And Data Defined

- `rtw89_8852a_phy_bb_regs[]` starts at line 9 and ends at line 1211. It is a static register script for RTL8852A baseband initialization.
- `rtw89_8852a_phy_radioa_regs[]` starts at line 1213 and continues beyond this chunk. The visible part is the beginning of the RF path-A initialization script.
- The file includes `phy.h`, `reg.h`, and `rtw8852a_table.h`. `rtw8852a_table.h` exposes the public table objects declared later in this same source file, not the static arrays directly.
- The entry type is `struct rtw89_reg2_def`, a two-field `{ u32 addr; u32 data; }` pair.
- The public consumers are the full-file table wrappers `rtw89_8852a_phy_bb_table` and `rtw89_8852a_phy_radioa_table`, which are outside this chunk but wrap these arrays with `ARRAY_SIZE()` and an RF path selector.

The BB table programs a broad set of baseband and PHY/AFE-like registers, including common control pages near `0x700`, `0xcxx`, path-specific paired ranges such as `0x12xx`/`0x32xx`, and many higher BB blocks in the `0x2xxx`, `0x4xxx`, `0x58xx`, and `0x78xx` ranges. Repeated paired writes to `0x586x` and `0x786x` indicate path A/path B mirrored baseband setup within one BB init script.

The RF path-A table uses small RF register addresses such as `0x00`, `0x01`, `0x02`, `0x03`, `0x18`, `0x33`, `0x3f`, `0x5f`, `0x60`, `0x61`, and many related RF pages. It begins with a larger header set for RFE/CV selection and then emits many conditional blocks for different package/configuration targets.

## Control Flow

There is no local runtime control flow in this source chunk. Control is encoded as data and interpreted by `rtw89_phy_init_reg()` in `phy.c`.

The relevant consuming flow is:

1. `rtw8852a.c` installs `&rtw89_8852a_phy_bb_table` as `chip->bb_table` and `&rtw89_8852a_phy_radioa_table` as `chip->rf_table[RF_PATH_A]`.
2. `rtw89_phy_init_bb_reg()` chooses the firmware-provided BB table if present, otherwise this chip table, and calls `rtw89_phy_init_reg(..., rtw89_phy_config_bb_reg, NULL)`.
3. `rtw89_phy_init_rf_reg()` chooses each RF table, including path A, and calls `rtw89_phy_init_reg()` with either `rtw89_phy_config_rf_reg`, a table-specific config hook, or `rtw89_phy_config_rf_reg_noio`.
4. `rtw89_phy_init_reg()` scans leading headline entries whose high nibble is `0xf`, selects a target by `rfe_type` and chip cut/CV, then walks the remaining entries.
5. Entries whose high nibble is `0x8`, `0x9`, `0xa`, `0xb`, or `0x4` are interpreted as conditional branch/check/end markers. Other entries are dispatched as real BB or RF writes when the current condition matches.

Delay pseudo-addresses are handled by the writer callbacks. For BB writes, `0xfe`/`0xfd`/`0xfc` cause millisecond delays and `0xfb`/`0xfa`/`0xf9` cause microsecond delays. RF config handles the same delay addresses before writing with a full RF mask. The visible RF path-A data uses conditional markers densely; changing their order changes which register writes are applied for a given RFE/CV target.

## State And Data Effects

- This chunk itself has no mutable C state. It contributes read-only static data to the driver image.
- When consumed, BB entries write 32-bit PHY/baseband registers through `rtw89_phy_write32()`. In DBCC mode, the same BB table can be replayed for `RTW89_PHY_1` with address offsets supplied by `rtw89_phy0_phy1_offset()`.
- RF entries write RF path-A registers through `rtw89_write_rf()` and are also packed into `rtw89_fw_h2c_rf_reg_info` pages so firmware can receive the RF register configuration.
- Conditional table headers and branches depend on runtime state: `rtwdev->efuse.rfe_type`, `rtwdev->hal.cv`, and for some newer chips `rtwdev->hal.acv`. For RTL8852A RF init the normal CV path is used.
- The BB table affects baseband reset readiness, PHY path configuration, digital/analog front-end setup, AGC/training-related tables, path-mirrored settings, and channel/RFE-specific default behavior.
- The RF path-A prefix affects radio path A power, gain, synthesizer, calibration, band/channel/package-specific RF register defaults, and firmware-side RF state used after init.

## Dependencies

- `sources/linux/drivers/net/wireless/realtek/rtw89/core.h` defines `struct rtw89_reg2_def` and `struct rtw89_phy_table`.
- `sources/linux/drivers/net/wireless/realtek/rtw89/phy.h` defines the table control encoding: headline extraction, condition extraction, branch marker nibbles, and delay/control conventions.
- `sources/linux/drivers/net/wireless/realtek/rtw89/phy.c` provides `rtw89_phy_init_reg()`, `rtw89_phy_init_bb_reg()`, `rtw89_phy_init_rf_reg()`, `rtw89_phy_config_bb_reg()`, and RF config callbacks that interpret these arrays.
- `sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852a.c` wires the final public table objects into the RTL8852A `rtw89_chip_info`.
- `sources/linux/drivers/net/wireless/realtek/rtw89/reg.h` supplies symbolic register names used by consumer code and related hardware definitions, although this chunk itself uses literal generated addresses.
- Runtime behavior also depends on firmware element override tables in `rtwdev->fw.elm_info`; if firmware provides a replacement BB or RF table, this static table may be bypassed.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. These are vendor hardware initialization constants; a one-bit change can silently misprogram RF/baseband hardware.
- Entry order is semantically significant. Later writes can intentionally override earlier writes, delays must remain in sequence, and condition markers only control following entries in parser order.
- The leading `0xf...` headline entries must stay contiguous at the start of each table. `rtw89_phy_sel_headline()` stops scanning at the first non-headline entry.
- Conditional marker entries such as `0x80010000`, `0x90010001`, `0x40000000`, `0xA0000000`, and `0xB0000000` are not normal registers. Treating them as MMIO/RF addresses outside the table parser would be wrong.
- Some physical source lines contain two table entries, commonly a branch marker followed by `{0x40000000, 0x00000000}`. Tools that count one entry per line will undercount and may split condition/check pairs incorrectly.
- RF register addresses below `0x100` have special handling for RF-v1 chips in no-I/O mode; although RTL8852A uses these as normal path-A RF writes, shared parser changes can affect this table.
- The chunk boundary at line 8206 cuts between a condition marker for target `0x90350001` and the associated RF register write at line 8207. Chunk-local syntax and branch-block analysis are therefore incomplete at the end.

## Unresolved Cross-Chunk References

- The rest of `rtw89_8852a_phy_radioa_regs[]` continues after line 8206 and closes much later at line 21600. This chunk cannot determine the full path-A RF table size or all branch block closures.
- The visible final condition marker at line 8206 selects a case whose actual `0x03f` write starts outside this chunk.
- `rtw89_8852a_phy_radiob_regs[]`, `rtw89_8852a_phy_nctl_regs[]`, TX power tables, and the public `rtw89_phy_table` wrapper definitions are outside this requested range.
- The full meaning of individual register values depends on RTL8852A hardware documentation and driver register definitions not present in this generated table.
- Firmware override behavior via `rtwdev->fw.elm_info` is outside this chunk, so whether these static tables are used on a given runtime system cannot be proven from this file slice alone.


### chunk_cf0336278750_0002 lines 8207-15452

# Chunk Research: chunk_cf0336278750_0002

Source path: `sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852a_table.c`  
Line range: 8207-15452

## Scope and Purpose

This chunk is a middle slice of the static RF Radio A initialization table for the Realtek RTW89 8852A wireless driver. It is inside:

`static const struct rtw89_reg2_def rtw89_8852a_phy_radioa_regs[]`

The table is exported later through `rtw89_8852a_phy_radioa_table` with `rf_path = RF_PATH_A`. The entries in this range are not functions or ordinary procedural code; they are interpreted by the common PHY table loader in `phy.c` and become conditional RF register writes during RF initialization.

The requested range starts in the middle of a conditional record for RF register `0x03F` and ends in the middle of another conditional record. Most visible entries repeatedly program RF register `0x03F` under selected RFE/CV package conditions, with `0x033` acting as a changing RF-side index/selector. A smaller transition around lines 13615-13617 writes RF register `0x0EE` and restarts the `0x033` sweep.

## APIs

The chunk contributes data to the following public table API:

- `rtw89_8852a_phy_radioa_table`, a `const struct rtw89_phy_table` exposed by `rtw8852a_table.h`.
- Its backing array is `rtw89_8852a_phy_radioa_regs[]`, whose element type is `struct rtw89_reg2_def`.
- The table is consumed by `rtw89_phy_init_rf_reg()`, which selects the chip RF table for each RF path and passes each matching entry to `rtw89_phy_config_rf_reg()` unless a chip-specific table callback overrides it.
- For this 8852A Radio A table, ordinary data entries are written through `rtw89_write_rf(rtwdev, RF_PATH_A, reg->addr, 0xfffff, reg->data)` in the default RF config path.

The visible data vocabulary is dominated by:

- RF register writes: `{0x033, ...}`, `{0x03F, ...}`, and the two visible `{0x0EE, ...}` writes.
- Conditional branch opcodes encoded in the high nibble of the `addr` field: `0x80010000`, `0x900...`, `0xA0000000`, and `0xB0000000`.
- Conditional check records encoded as `{0x40000000, 0x00000000}` after each branch selector.

This chunk defines no callable C API, but it materially affects the runtime RF programming sequence selected for RTL8852A path A.

## Control Flow

The runtime control flow is supplied by the PHY table interpreter, not by this file directly.

At RF initialization, `rtw89_phy_init_rf_reg()` iterates RF paths, chooses the path table, and calls `rtw89_phy_init_reg()`. That helper first selects a headline entry from the start of the table based on `rtwdev->efuse.rfe_type` and `rtwdev->hal.cv` or `rtwdev->hal.acv`, then scans the non-headline records. During that scan:

- `PHY_COND_BRANCH_IF` (`0x8...`) and `PHY_COND_BRANCH_ELIF` (`0x9...`) load a candidate target.
- `PHY_COND_CHECK` (`0x4...`) compares the candidate target with the selected headline target and decides whether following data entries are active.
- `PHY_COND_BRANCH_ELSE` (`0xA...`) activates fallback behavior if an earlier branch matched.
- `PHY_COND_BRANCH_END` (`0xB...`) resets matching state for the next conditional block.
- Any entry whose high nibble is not a condition is passed to the RF config callback when the current condition is matched.

Within this chunk, the repeated local pattern is:

1. Program selector register `0x033` with an increasing index-like value.
2. Open a conditional branch for a target such as `0x80010000` or `0x90010001`.
3. Immediately emit a `0x40000000` check record.
4. Emit one or more `0x03F` RF register writes for the matched package target.
5. Continue through `0x900...` alternatives, then use `0xA0000000`/`0xB0000000` to close the block.

The chunk starts at line 8207 after the `0x033 = 0x12` selector has already been set by the prior chunk, and it ends at line 15452 after a trailing `0x90340002` branch/check pair whose corresponding `0x03F` data appears after this chunk.

## State and Data Model

This chunk stores immutable driver data in kernel `.rodata`. The mutable state is external:

- `rtwdev->efuse.rfe_type` selects the RFE portion of the condition target.
- `rtwdev->hal.cv` or `rtwdev->hal.acv` selects the cut/version portion, depending on chip behavior.
- The RF table's `rf_path` field forces ordinary writes in this array to RF path A.
- `rtw89_fw_h2c_rf_reg_info` may accumulate RF register writes for firmware H2C RF configuration after direct writes, depending on the RF config path.

Visible table state in this slice:

- The range contains 7246 `struct rtw89_reg2_def`-style entries by line count/pair parsing.
- `0x03F` appears as the main programmed RF register, with 3467 visible writes.
- `0x033` appears 203 times as a selector/index register. The first complete visible selector block starts at `0x13` on line 8233; the last complete selector seen before the chunk end is `0x55` on line 15415. A second sweep starts at `0x00` on line 13617 after the `0x0EE` writes.
- `0x0EE` appears twice at lines 13615-13616 with values `0x00000000` and `0x00004000`, marking an internal mode/bank transition before the selector sweep restarts.
- Conditional records include repeated RFE/CV targets for RFE values encoded as `0x01`, `0x02`, `0x03`, `0x25`, `0x26`, `0x32`, `0x33`, `0x34`, `0x35`, and `0x36`, each commonly emitted for CV/package suffixes `0x01` and `0x02`.

The actual semantic meaning of individual `0x03F` values is not documented in this table file. They appear to be vendor-provided RF calibration/programming constants selected by package/channel/index state.

## Dependencies

Direct source dependencies for this table file are:

- `phy.h`, for `struct rtw89_reg2_def`, `struct rtw89_phy_table`, RF path constants, and PHY condition decoding macros.
- `reg.h`, included by the table source but not directly referenced by symbolic register names in this chunk.
- `rtw8852a_table.h`, which declares the exported table objects.

Runtime dependencies are:

- `rtw89_phy_init_rf_reg()` and `rtw89_phy_init_reg()` in `phy.c`, which implement headline selection and conditional table scanning.
- `rtw89_phy_config_rf_reg()` in `phy.c`, which handles delay pseudo-registers and writes ordinary RF entries.
- `rtw89_write_rf()` and the chip RF write operation, which perform the actual path-A RF register access.
- EFUSE and HAL state (`rfe_type`, `cv`, and possibly `acv`) that decide which conditional records are applied.
- Firmware RF H2C support, because RF writes may also be stored and sent through `rtw89_phy_config_rf_reg_fw()` after table scanning.

## Risks and Edge Cases

The biggest risk is that this table is dense hardware programming data with almost no symbolic names. Small changes to any address, condition opcode, selector value, or RF constant can silently alter RF calibration behavior for a specific RFE/CV combination.

Conditional structure integrity matters. The loader maintains `is_matched` and `target_found` state across branch, check, else, and end records. Missing or reordered `0x40000000`, `0xA0000000`, or `0xB0000000` entries can cause the wrong package-specific RF write to execute or can trigger the loader warning path for failed CR loading.

The chunk boundaries are unsafe for standalone editing. Line 8207 begins after the condition selector that controls the visible `0x03F` writes, and line 15452 ends before the data write for the trailing branch. Any verification or transformation must include adjacent chunks to preserve complete conditional blocks.

The values are path-specific. This array is exported as the Radio A table, while a separate `rtw89_8852a_phy_radiob_regs[]` table begins much later for RF path B. Mirroring edits between A and B without confirming the corresponding Radio B chunk would be risky.

The RF config path has a `noio` mode and firmware offload accumulation. Direct RF writes, no-I/O storage behavior, and firmware H2C packaging do not all treat entries identically, especially for special delay addresses. This chunk does not contain delay pseudo-registers (`0xf9`-`0xfe`), but it does contain condition opcodes that must be interpreted before config callbacks see ordinary data.

## Unresolved Cross-Chunk References

- The definition of `rtw89_8852a_phy_radioa_regs[]` starts at line 1213, outside this chunk. Its headline entries determine which `0x8...`/`0x9...` targets in this chunk match a given device.
- Lines 8187-8206 in the previous chunk set up the `0x033 = 0x12` block that this chunk continues at line 8207.
- Lines 15453-15460 in the next chunk complete the conditional block that is cut off at line 15452.
- The Radio A table continues until line 21600, so later RF selector sweeps and closing table state are outside this chunk.
- The Radio B counterpart starts at line 21601; whether the same calibration constants appear for path B must be resolved by another chunk.
- The symbolic meaning of RF registers `0x033`, `0x03F`, and `0x0EE` is not defined in this file. It requires Realtek RF documentation or inference from RFK code and adjacent table chunks.


### chunk_d110ab69df78_0003 lines 15453-22870

# Chunk Research: chunk_d110ab69df78_0003

Source: `sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852a_table.c`
Line range: 15453-22870

## Scope

This chunk is a data-only slice of the RTL8852A PHY RF register tables. It begins mid-stream inside `rtw89_8852a_phy_radioa_regs[]`, reaches the end of that RF path A table at line 21599, starts `rtw89_8852a_phy_radiob_regs[]` at line 21601, and continues into an early portion of the RF path B table through line 22870. There are no C functions, branches, loops, or local variables declared in this range; the executable behavior is encoded as ordered `struct rtw89_reg2_def` entries.

## APIs and Data Structures

The visible entries are all two-field register definitions:

- `struct rtw89_reg2_def { u32 addr; u32 data; }` from `core.h`.
- RF tables are exported later through `struct rtw89_phy_table`, where `.regs` points at the static array, `.n_regs` is `ARRAY_SIZE(...)`, and `.rf_path` selects `RF_PATH_A` or `RF_PATH_B`.
- The two affected arrays are `rtw89_8852a_phy_radioa_regs[]` and `rtw89_8852a_phy_radiob_regs[]`.
- `rtw8852a.c` wires these tables into chip metadata as `chip->rf_table[RF_PATH_A]` and `chip->rf_table[RF_PATH_B]`.

No callable API is defined by this chunk directly. Its public surface is indirect: the table objects are consumed by `rtw89_phy_init_rf_reg()`, which selects the chip RF table for each RF path and passes it to `rtw89_phy_init_reg()`.

## Encoded Control Flow

The table is interpreted by the generic PHY loader rather than by code in this file. `rtw89_phy_init_reg()` scans any initial `0xF...` headline entries, chooses the best target for current `rfe_type` and chip cut/version, then walks the rest of the array. The high nibble of `addr` is used as a condition opcode:

- `0x8...` starts an `if` branch for a target.
- `0x9...` starts an `elif` branch.
- `0xA0000000` is the `else` branch.
- `0xB0000000` ends the branch group.
- `0x40000000` is the condition check marker.
- Ordinary low RF addresses, such as `0x03F`, `0x033`, `0x087`, `0x005`, `0x0ED`, and `0x03E`, are applied only when the active branch matches.

The repeated pattern is:

1. One branch target entry such as `{0x80010000, 0x00000000}` or `{0x90360002, 0x00000000}`.
2. A `{0x40000000, 0x00000000}` check entry.
3. One or more RF register writes.
4. Optional `else` and branch-end markers.

For normal RF config on RTL8852A, the table uses the default `rtw89_phy_config_rf_reg()` callback because the table definition does not override `.config`. That callback writes `reg->data` to `reg->addr` on the active RF path using `rtw89_write_rf()`, and it also stores non-delay writes for possible firmware H2C RF configuration batching. Delay pseudo-registers `0xfe` through `0xf9` are recognized by the callback, though this chunk primarily shows real RF registers and conditional markers.

## State and Register Content

The chunk contains generated RF programming state for path A and the beginning of path B:

- Lines 15453-21599 continue and finish `rtw89_8852a_phy_radioa_regs[]`.
- Lines 21601-22870 start `rtw89_8852a_phy_radiob_regs[]`.
- Path B begins with 21 `0xF...` headline entries mapping RFE/CV targets to table indexes, then enters conditional RF writes at line 21623.
- The sampled/generated pattern count in this line window is about 10,555 register-pair literals, including 21 headline entries, 3,440 branch/condition-address entries, 3,140 `{0x40000000, 0x00000000}` check markers, and 3,188 writes to RF register `0x03F`.

Within path A, this chunk is dominated by repeated conditional writes to RF registers `0x03F` and `0x033`. The `0x033` writes appear to select table/subtable indexes, while `0x03F` carries associated RF calibration/gain-like values. Common value families visible in the path A section include `0x000008xx`, `0x000039xx`, `0x000019xx`, `0x000009xx`, `0x000001xx`, and `0x000000xx`, with per-target deltas for targets such as `0x9025...`, `0x9026...`, `0x9032...`, and `0x9036...`.

At the end of path A, lines 21580-21598 close a conditional group with writes to RF register `0x087`, then write `{0x002, 0x00000000}` and `{0x067, 0x00000056}` before the array terminator.

Path B starts similarly to path A but with path-B-specific initial values:

- Lines 21602-21622 define RFE/CV headlines from `0xF0010000` through `0xF0360002`.
- Lines 21623-21670 initialize RF register `0x005` conditionally, using `0x00000001` for the first branch and `0x00000000` for many later branches.
- Around lines 22000-22053, conditional writes set `0x0A5` and `0x0ED`, with branch-specific nonzero values such as `0x000B0000` and `0x00008000`.
- Lines 22054-22120 switch to a dense sequence of direct RF register programming involving `0x033`, `0x03E`, `0x03F`, `0x03D`, `0x0ED`, `0x018`, and `0x002`.
- Lines 22840-22870 are inside another repeated conditional block for `0x033`/`0x03F` values and continue beyond the chunk boundary.

## Dependencies

This chunk depends on the PHY table interpreter and RF write path outside the chunk:

- `phy.h` defines `get_phy_headline()`, `get_phy_target()`, `get_phy_cond()`, branch opcode values, and `PHY_COND_DONT_CARE`.
- `phy.c` implements `rtw89_phy_sel_headline()`, `rtw89_phy_init_reg()`, `rtw89_phy_config_rf_reg()`, and the firmware RF-reg H2C store path.
- `core.h` defines `struct rtw89_reg2_def` and `struct rtw89_phy_table`.
- `rtw8852a_table.h` declares the exported table objects.
- `rtw8852a.c` attaches `rtw89_8852a_phy_radioa_table` and `rtw89_8852a_phy_radiob_table` to the RTL8852A chip descriptor.

The table semantics also depend on runtime hardware state: `rtwdev->efuse.rfe_type`, `rtwdev->hal.cv` or `rtwdev->hal.acv`, the chip RF path count, and whether initialization is running in `noio` mode.

## Risks

The main risks are data integrity and control-marker correctness:

- The chunk starts mid-conditional group and ends mid-conditional group, so local validation cannot prove branch nesting balance for the full arrays.
- A single incorrect high-nibble marker can change loader control flow, causing an RF register write to be skipped, applied to the wrong RFE/CV package, or triggering `failed to load CR` handling on an unmatched `else`.
- A wrong `0xF...` headline at the start of path B would select the wrong conditional target for the whole RF path.
- The high repetition makes copy/paste or generator drift hard to detect in review; nearby branches often differ by one bit or one small value.
- Since table entries are `static const`, there is no runtime range checking for RF address validity beyond what the common loader implies.
- Path A and path B are loaded separately but share the same interpreter; mistaken table boundaries would misassign path-specific RF state.

## Unresolved Cross-Chunk References

- The declaration and early content of `rtw89_8852a_phy_radioa_regs[]` are before this chunk, including the path A headline table and earlier RF programming groups.
- The final table wrapper for `rtw89_8852a_phy_radioa_table` is after this chunk at the end of the file.
- The rest of `rtw89_8852a_phy_radiob_regs[]` continues after line 22870 and is required to understand whether the branch group at the chunk end closes correctly.
- The generic loader in `phy.c` determines all actual control flow and error handling; this chunk alone contains only the data consumed by that loader.
- Hardware meaning for individual RF addresses such as `0x03F`, `0x033`, `0x087`, `0x005`, `0x0ED`, and `0x0A5` is not documented in this chunk and must be inferred from Realtek RF specs, generator inputs, or other table chunks.


### chunk_57267244995c_0004 lines 22871-30641

# Chunk Research: chunk_57267244995c_0004

Source: `sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852a_table.c`
Line range: 22871-30641

## Scope

This chunk is entirely inside the oversized static RF register table:

`static const struct rtw89_reg2_def rtw89_8852a_phy_radiob_regs[]`

The table begins at line 21601 and is later exported through `rtw89_8852a_phy_radiob_table` with `.rf_path = RF_PATH_B`. The requested range is not aligned to a C declaration boundary: line 22871 starts in the middle of a conditional register-write block, and line 30641 stops before the current block is complete.

## APIs and Data Shape

The chunk contributes `struct rtw89_reg2_def` rows, where each row has:

- `addr`: either an RF register address or a table-control opcode encoded in the high nibble.
- `data`: the value to write when the row is selected by the PHY table interpreter.

The relevant public table object is `rtw89_8852a_phy_radiob_table`, whose fields are:

- `.regs = rtw89_8852a_phy_radiob_regs`
- `.n_regs = ARRAY_SIZE(rtw89_8852a_phy_radiob_regs)`
- `.rf_path = RF_PATH_B`

The table is connected to the RTL8852A chip definition in `rtw8852a.c` via `.rf_table = { &rtw89_8852a_phy_radioa_table, &rtw89_8852a_phy_radiob_table }`. Runtime initialization reaches it through `rtw89_phy_init_rf_reg()`, which chooses the path table and calls `rtw89_phy_init_reg()`.

## Control Flow

There are no C functions or branches in this chunk. Control flow is data-driven by the PHY table interpreter in `phy.c`.

Important interpreter rules visible from the shared loader:

- `get_phy_cond(addr)` uses bits 31:28 of `addr`.
- `0x8...` is `PHY_COND_BRANCH_IF`.
- `0x9...` is `PHY_COND_BRANCH_ELIF`.
- `0x4...` is `PHY_COND_CHECK`.
- `0xa...` is `PHY_COND_BRANCH_ELSE`.
- `0xb...` is `PHY_COND_BRANCH_END`.
- Rows with ordinary RF addresses, such as `0x033` and `0x03F`, are passed to the selected RF config callback when the current condition matches the active RFE/CV target.

The chunk repeatedly uses a selector pattern:

- Write `0x033` with an index-like selector value.
- Enter a sequence of conditional branches for target encodings such as `0x80010000`, `0x90010001`, `0x90020001`, `0x90030001`, `0x90250001`, `0x90260001`, `0x90320001`, through `0x90360002`.
- Use `0x40000000` as the check row after each branch marker.
- Write RF register `0x03F` with the selected value.
- Close each selector sequence with `0xA0000000`/`0xB0000000` branch rows around the fallback/default write.

Within this line range, there are 186 `0x033` selector writes and 3,084 `0x03F` writes. The visible selector values start after a partial prior group, continue through repeated ranges, and reach `0x00000039` near the end of the chunk.

## State Effects

The chunk mutates hardware state only when interpreted during RF initialization. The main state effects are:

- RF path B register writes through `rtw89_phy_config_rf_reg()` unless firmware-provided table overrides are used.
- Repeated writes to RF register `0x033`, apparently selecting an internal RF page/index/group before the following `0x03F` value is applied.
- Repeated writes to RF register `0x03F`; visible values range from `0x00000000` through high calibration/table constants such as values in the `0x6f000` range.
- Conditional selection depends on `rtwdev->efuse.rfe_type` and `rtwdev->hal.cv` or ACV selection in the generic interpreter.

The RF writer path uses `rtw89_write_rf(rtwdev, rf_path, reg->addr, 0xfffff, reg->data)` for normal RF rows. It also stores non-delay RF writes into an H2C RF register buffer via `rtw89_phy_cofig_rf_reg_store()` for later firmware notification.

## Dependencies

This chunk depends on:

- `struct rtw89_reg2_def` and `struct rtw89_phy_table` in `core.h`.
- PHY condition decoding macros in `phy.h`, including `get_phy_cond()`, `get_phy_target()`, and the `PHY_COND_*` constants.
- `rtw89_phy_init_reg()` for interpreting condition rows and calling the config callback.
- `rtw89_phy_init_rf_reg()` for selecting the RF table per path and passing `RF_PATH_B`.
- `rtw89_phy_config_rf_reg()` and `rtw89_write_rf()` for the actual RF writes.
- RTL8852A chip info in `rtw8852a.c`, which wires this table into `.rf_table[RF_PATH_B]`.

## Risks

- The requested range is a mid-table slice. Edits at either boundary can silently corrupt a conditional block because branch markers, checks, and RF writes are interpreted sequentially across chunk boundaries.
- The table encoding is dense and mostly literal numeric hardware programming. There are no symbolic register names or comments in this chunk, so semantic verification requires the RF programming guide or comparison with known-good vendor tables.
- `0x033` appears to select context for subsequent `0x03F` writes; omitting or reordering a selector write can make later `0x03F` data target the wrong internal RF state.
- Conditional opcodes are encoded in the same `addr` field as RF register addresses. Numeric-looking changes can accidentally turn a hardware write into a control row, or vice versa, if the high nibble changes.
- Runtime behavior varies by RFE/CV target. A table row may be dead for one board/package but active for another, so single-device smoke tests may not cover all branches.

## Unresolved Cross-Chunk References

- The beginning of this chunk continues a selector/branch block that started before line 22871. The preceding chunk is needed to identify the active `0x033` selector and branch marker for the first visible `0x03F` rows.
- The chunk ends at line 30641 in the middle of the `0x033 = 0x00000039` sequence. The following chunk is needed to complete the branch alternatives and closing rows for that selector.
- The full `rtw89_8852a_phy_radiob_regs[]` table includes headline rows and earlier condition targets before this slice. Those are required to know which RFE/CV package choices can select each branch in this chunk.
- Hardware meaning for RF registers `0x033` and `0x03F`, and the target encodings such as `0x90010001` and `0x90360002`, is not explained in this chunk and must be resolved from adjacent table-generation context, Realtek RF documentation, or matching vendor sources.


### chunk_7c32c66df5bd_0005 lines 30642-37911

# Chunk Research: chunk_7c32c66df5bd_0005

Source path: `sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852a_table.c`
Line range: 30642-37911

## Scope

This chunk is a middle slice of the `static const struct rtw89_reg2_def rtw89_8852a_phy_radiob_regs[]` initializer. The array begins at line 21601 and continues past this chunk until just before the `rtw89_8852a_phy_nctl_regs[]` declaration at line 42246. The requested range starts in the middle of one conditional RF register block and ends immediately before the next block begins at line 37912, so it is not syntactically standalone C.

The visible content is a dense sequence of `{ addr, data }` register pairs for RTL8852A RF path B. Most entries are writes to RF register `0x03f` under generated branch/check markers. The tail of the chunk switches to smaller calibration/control sequences touching `0x0ee`, `0x0ef`, `0x03c`, `0x03d`, `0x03e`, `0x0ec`, and `0x02f`.

## APIs And Data Defined

- The chunk contributes data to `rtw89_8852a_phy_radiob_regs[]`; it defines no function and no standalone external symbol.
- The array element type is `struct rtw89_reg2_def`, declared in `core.h` as two `u32` fields: `addr` and `data`.
- The exported wrapper is outside the chunk: `rtw89_8852a_phy_radiob_table` points at `rtw89_8852a_phy_radiob_regs`, sets `n_regs = ARRAY_SIZE(...)`, and sets `rf_path = RF_PATH_B`.
- `rtw8852a.c` installs the wrapper in the chip info as `rf_table[RF_PATH_B]`, alongside the RF path A table.
- Counting brace pairs in the requested range, this chunk contains 7,270 visible register-table entries. It includes 3,452 visible writes to RF register `0x03f`, 225 visible writes to RF register `0x033`, 23 visible writes to `0x0ec`, and repeated generated conditional markers.

## Control Flow

There is no direct C control flow in this chunk. Runtime control flow is supplied by the generic PHY table loader:

- `rtw89_phy_init_rf_reg()` iterates RF paths from `RF_PATH_A` to `chip->rf_path_num`, selects `elm_info->rf_radio[path]` if firmware element data overrides the built-in table, otherwise falls back to `chip->rf_table[path]`, and then calls `rtw89_phy_init_reg()`.
- `rtw89_phy_init_reg()` first calls `rtw89_phy_sel_headline()` to select a table headline based on `rtwdev->efuse.rfe_type` and chip cut/version (`hal.cv`, or `hal.acv` only for RTL8922D).
- During iteration, high-nibble encodings in `addr` are treated as branch-control records: `0x8...` and `0x9...` establish IF/ELIF targets, `0x4...` performs the check against the selected headline target, `0xa...` is ELSE, and `0xb...` ends the branch group.
- Only entries reached while `is_matched` is true are sent to the RF config callback.
- For this RF table, the default callback is `rtw89_phy_config_rf_reg()`, which writes normal entries with `rtw89_write_rf(rtwdev, RF_PATH_B, reg->addr, 0xfffff, reg->data)` and stores the same command into a firmware H2C RF-reg buffer.
- In `noio` mode, the callback becomes `rtw89_phy_config_rf_reg_noio()`, which skips direct RF writes and stores only eligible entries for firmware transfer. The visible chunk does not contain the delay pseudo-addresses `0xf9` through `0xfe`.

The repeated local pattern is:

- write selector register `0x033` to a channel/group-like index;
- enter one or more conditional blocks using marker addresses such as `0x80010000`, `0x90010001`, `0x90020001`, `0x90030001`, `0x90250001`, `0x90260001`, `0x90320001` through `0x90360002`, `0xa0000000`, and `0xb0000000`;
- within the selected branch, write the actual RF payload, usually to `0x03f`.

The first visible lines continue a `0x033 = 0x3a` block that began before line 30642. The last visible lines complete a branch-conditioned `0x0ec` block and then write an unconditional sequence ending with `{0x02f, 0x0002260d}` at line 37911; the next line begins a new branch-conditioned `0x0de` block outside this chunk.

## State And Data Effects

- The table is `static const`, so this source range itself mutates no state.
- When consumed, matched entries program RTL8852A RF path B hardware registers. The most common target in this range is RF register `0x03f`, with visible data values ranging from `0x00000040` to `0x000305bc`.
- The visible branch markers influence which RF settings are applied for the device's RFE/CV combination. They are not hardware writes if interpreted by `rtw89_phy_init_reg()` as control records.
- `rtw89_phy_config_rf_reg()` also mirrors applied RF writes into `struct rtw89_fw_h2c_rf_reg_info`; after each RF path is processed, `rtw89_phy_config_rf_reg_fw()` sends the accumulated pages to firmware via `rtw89_fw_h2c_rf_reg()`.
- The tail writes configure additional RF state around `0x0ee/0x0ef`, selector `0x033`, registers `0x03c/0x03d/0x03e/0x03f`, `0x0ec`, and `0x02f`. Exact hardware meanings are not documented in this file.

## Dependencies

- `rtw8852a_table.c` includes `rtw8852a_table.h`; the table wrapper is declared there for use by the chip implementation.
- `struct rtw89_reg2_def` and `struct rtw89_phy_table` are declared in `core.h`.
- Branch encoding helpers and constants are declared in `phy.h`: `get_phy_headline()`, `get_phy_target()`, `get_phy_cond()`, `get_phy_cond_rfe()`, `get_phy_cond_cv()`, `PHY_COND_BRANCH_IF`, `PHY_COND_BRANCH_ELIF`, `PHY_COND_BRANCH_ELSE`, `PHY_COND_BRANCH_END`, `PHY_COND_CHECK`, and `PHY_COND_DONT_CARE`.
- Runtime consumers are in `phy.c`: `rtw89_phy_init_rf_reg()`, `rtw89_phy_init_reg()`, `rtw89_phy_sel_headline()`, `rtw89_phy_config_rf_reg()`, `rtw89_phy_config_rf_reg_noio()`, and `rtw89_phy_config_rf_reg_fw()`.
- Hardware write and firmware handoff dependencies include `rtw89_write_rf()`, `rtw89_fw_h2c_rf_reg()`, `RTW89_H2C_RF_PAGE_SIZE`, and `RTW89_H2C_RF_PAGE_NUM`.
- Chip-level wiring is in `rtw8852a.c`, where `rtw89_8852a_phy_radiob_table` is assigned to `rf_table[RF_PATH_B]`.

## Risks And Invariants

- Positional integrity is critical. The loader scans the table in order and maintains branch state across entries; adding, deleting, or reordering any control marker or RF write can change which path-B values are programmed.
- Chunk boundaries split logical blocks. The beginning depends on a preceding selector/branch context, and the next block after line 37911 is not included. This chunk must be merged with adjacent chunks to validate complete table syntax and block balance.
- Generated marker addresses look like normal `{addr,data}` pairs but are consumed as control records by `rtw89_phy_init_reg()`. Treating `0x800...`, `0x900...`, `0xa0000000`, `0xb0000000`, or `0x40000000` as ordinary RF register writes would be incorrect.
- The table has no local bounds or semantic validation. Oversized H2C storage is detected only during `rtw89_phy_config_rf_reg_fw()` after entries have been accumulated.
- RF register meanings are opaque here. Manual edits to values such as `0x03f` payloads or the tail calibration sequence could alter transmit/receive calibration, channel behavior, or regulatory-sensitive RF characteristics without compiler-visible failures.
- The built-in table can be bypassed by firmware element data (`elm_info->rf_radio[path]`), so runtime behavior may differ when firmware supplies replacement RF tables.

## Unresolved Cross-Chunk References

- The declaration and headline records of `rtw89_8852a_phy_radiob_regs[]` are before this chunk, so the exact selected `cfg_target` values cannot be derived from this range alone.
- The preceding entries for the block active at line 30642 are outside the range.
- The continuation after line 37911, including the `0x0de` block and the final closing brace of `rtw89_8852a_phy_radiob_regs[]`, is outside the range.
- The corresponding RF path A data, BB data, NCTL data, and any generated-source metadata for these constants are outside the chunk.
- The hardware documentation that maps RF registers `0x033`, `0x03f`, `0x0ec`, `0x0ee`, `0x0ef`, and `0x02f` to named RF functions is not visible in this source file.


### chunk_a84e04166235_0006 lines 37912-45617

# Chunk Research: chunk_a84e04166235_0006

Source path: `sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852a_table.c`
Line range: 37912-45617

## Scope

This chunk is a data-heavy middle slice of the RTL8852A table source. It starts inside `rtw89_8852a_phy_radiob_regs[]`, finishes that RF path-B register-programming table at line 42244, defines the full `rtw89_8852a_phy_nctl_regs[]` table at lines 42246-43283, defines TX power by-rate and thermal tracking tables at lines 43285-43378, defines the complete 2 GHz TX power limit table at lines 43380-45568, and begins the 5 GHz TX power limit table at lines 45570-45617.

## APIs And Export Surface

The chunk itself defines mostly `static const` arrays, except the TX power limit arrays are file-local by declaration style but later referenced by exported/default parameter structs in the same translation unit. The externally visible objects are constructed after this chunk:

- `rtw89_8852a_phy_radiob_table` points at `rtw89_8852a_phy_radiob_regs` with `rf_path = RF_PATH_B`.
- `rtw89_8852a_phy_nctl_table` points at `rtw89_8852a_phy_nctl_regs` with a don't-care RF path.
- `rtw89_8852a_byr_table` wraps `rtw89_8852a_txpwr_byrate` and uses `rtw89_phy_load_txpwr_byrate`.
- `rtw89_8852a_trk_cfg` exposes all `_txpwr_track_delta_swingidx_*` arrays to 8852A RFK/TSSI code.
- `rtw89_8852a_dflt_parms` points `rule_2ghz.lmt` to `rtw89_8852a_txpwr_lmt_2g`; its `rule_5ghz.lmt` target starts in this chunk but is completed by a later chunk.

The table header exports the wrapper/configuration objects, not the raw arrays. The raw array type contracts come from `struct rtw89_reg2_def`, `struct rtw89_phy_table`, `struct rtw89_txpwr_table`, `struct rtw89_rfe_parms`, and `struct rtw89_txpwr_byrate_cfg`.

## Control Flow

There is no executable function body in this chunk; control flow is encoded as table order and table dimensions.

For RF and NCTL initialization, generic PHY code iterates `struct rtw89_phy_table` entries in order through `rtw89_phy_init_reg()`. That code first treats leading entries whose encoded addresses look like PHY condition headlines as a condition-selection block, using EFUSE RFE type and chip cut/version to choose a matching target. The RF-B rows visible at the beginning continue a long conditional register stream using pseudo-addresses such as `0x80010000`, `0x90010001`, `0x40000000`, `0xA0000000`, and `0xB0000000` around real RF register writes. After the chosen condition target is found, the generic walker passes normal rows to the table's config callback.

`rtw89_8852a_phy_nctl_regs[]` is consumed by `rtw89_phy_init_rf_nctl()`: the driver preinitializes/reset-checks NCTL, chooses either firmware-provided NCTL elements or `chip->nctl_table`, then applies this table with the BB register config callback. The table ends by toggling `0x8080` and clearing `0x8088`, which appear to act as NCTL load/commit or mode-control registers.

`rtw89_8852a_txpwr_byrate[]` is iterated by `rtw89_phy_load_txpwr_byrate()`. Each entry supplies band, NSS, rate section, starting rate index (`shf`), byte count (`len`), and a packed little-endian byte payload. The loader shifts `data` by 8 bits per byte and writes each raw by-rate value into the runtime `rtwdev->byr[band][0]` rate tree.

Thermal tracking tables are selected in `rtw8852a_rfk.c` by channel subband and RF path. 2 GHz selects `2ga`/`2gb`; 5 GHz band 1, 3, and 4 select rows 0, 1, and 2 of the 5 GHz arrays. The RFK code expands each 30-entry `DELTA_SWINGIDX_SIZE` table into 64 thermal-offset slots, negating the down table for lower slots and using the up table for upper slots, with the last entry repeated when the thermal delta exceeds 29.

TX power limits are read by `rtw89_phy_read_txpwr_limit()`. The code indexes the multidimensional arrays by bandwidth, TX count, rate section, beamforming state, regulatory domain, and channel index. If a regulatory-domain-specific cell is zero, it falls back to the `RTW89_WW` cell. The resulting RF-domain limit is converted to MAC units and combined with SAR, TPE constraint, and optional antenna-gain offsets.

## State And Data Shape

The RF-B section in this chunk is append-only static register programming data. Its correctness depends on exact ordering because condition selectors and write rows are interleaved. The array is later exposed with `ARRAY_SIZE`, so no explicit length field is maintained in this chunk.

The NCTL table has several recognizable phases:

- Early NCTL/control setup at `0x8000` through the low `0x82xx` ranges.
- A large zero-initialization region spanning many contiguous addresses from roughly `0x8d00` through `0x94bc`.
- Calibration/lookup payloads at `0x9f04` through `0x9f2c`.
- A dense microcode-like or sequencer payload from `0x8500` through `0x8c0c`.
- Final control writes at `0x8080` and `0x8088`.

The by-rate table has 25 entries. Values such as `0x50505050`, `0x484c5050`, `0x44484c50`, and `0x34383c40` encode four signed/unsigned byte-sized raw power offsets or limits per entry. Two CCK-related rows use zero data.

The thermal tracking tables have fixed `DELTA_SWINGIDX_SIZE == 30`. There are separate positive and negative swing-index tables for path A and path B, for 2 GHz OFDM/CCK and 5 GHz subbands. The 5 GHz arrays have three rows, matching the subband indexing visible in the RFK consumer.

`rtw89_8852a_txpwr_lmt_2g` has dimensions:

`[RTW89_2G_BW_NUM][RTW89_NTX_NUM][RTW89_RS_LMT_NUM][RTW89_BF_NUM][RTW89_REGD_NUM][RTW89_2G_CH_NUM]`

It is fully contained in this chunk and uses sparse designated initializers. Unspecified cells default to zero, which is semantically important because zero triggers fallback in the read path. Values include normal power limits such as 34, 40, 52, 56, 68, and sentinel-like high values such as 127. The table covers many regulatory domains, including `RTW89_WW`, `FCC`, `ETSI`, `MKK`, `IC`, `KCC`, `ACMA`, `CHILE`, `UKRAINE`, `MEXICO`, `CN`, `QATAR`, and `UK`.

`rtw89_8852a_txpwr_lmt_5g` begins at line 45570. This chunk only shows its declaration and initial `RTW89_WW` entries for bandwidth index 0, one TX path, rate sections 1 and the beginning of 2. The rest of the 5 GHz limits are in later chunks.

## Dependencies

Compile-time dependencies include:

- `rtw8852a_table.h` and its inclusion of `core.h`.
- `struct rtw89_reg2_def`, `struct rtw89_phy_table`, `struct rtw89_txpwr_table`, and `struct rtw89_rfe_parms` from `core.h`.
- `struct rtw89_txpwr_byrate_cfg` and `struct rtw89_txpwr_track_cfg` from `phy.h`.
- Dimension and enum constants such as `RTW89_2G_BW_NUM`, `RTW89_5G_BW_NUM`, `RTW89_NTX_NUM`, `RTW89_RS_LMT_NUM`, `RTW89_BF_NUM`, `RTW89_REGD_NUM`, `RTW89_2G_CH_NUM`, `RTW89_5G_CH_NUM`, and `DELTA_SWINGIDX_SIZE`.
- Regulatory-domain enum values such as `RTW89_WW`, `RTW89_FCC`, `RTW89_ETSI`, `RTW89_MKK`, `RTW89_IC`, `RTW89_KCC`, `RTW89_ACMA`, `RTW89_CHILE`, `RTW89_UKRAINE`, `RTW89_MEXICO`, `RTW89_CN`, `RTW89_QATAR`, and `RTW89_UK`.

Runtime dependencies include the chip-info wiring in `rtw8852a.c`, firmware element override paths for RF/NCTL tables, EFUSE RFE/cut-version state for condition selection, regulatory state for TX power domain choice, SAR/TPE constraints, and RFK/TSSI thermal state.

## Risks

The largest risk is silent semantic drift in generated table data. The compiler validates array dimensions and initializer syntax, but it cannot validate whether a register/value pair, condition headline, regulatory limit, or packed by-rate byte is correct for RTL8852A hardware.

The RF-B rows at the chunk start are inside an already-open table. A split or merge error around line 37912 could remove the opening declaration from context or make condition blocks unbalanced. Because the generic parser uses encoded pseudo-addresses for condition flow, a single misplaced selector row can cause many following RF writes to apply to the wrong RFE/CV case.

The NCTL table contains long contiguous zero writes and dense opaque sequencer payloads. These are easy to truncate or reorder during regeneration. The final `0x8080`/`0x8088` writes are especially stateful because they look like control toggles after payload loading.

The by-rate loader trusts `cfg->len`, `cfg->shf`, `cfg->band`, `cfg->nss`, and `cfg->rs`. Incorrect rows may write valid memory but wrong runtime rate descriptors. Values are packed into `u32`, so `len` must stay at or below four for this table form.

The thermal arrays must remain exactly 30 entries long and aligned with RFK's path/subband selection. Missing or reordered rows would not necessarily fail compilation but would alter TSSI compensation over temperature.

The TX power limit tables use zero as both a C default and a runtime fallback signal. An omitted regulatory-specific initializer is not equivalent to an explicit low limit; it means "try WW fallback." Conversely, explicitly setting a low nonzero value prevents fallback and can reduce power. The frequent `127` values likely mean an effectively unbounded/default cap in this data format, so treating them as ordinary dBm values would be wrong.

The chunk ends inside `rtw89_8852a_txpwr_lmt_5g`. Any chunk merge must preserve continuity with later lines before compiling or reviewing the full 5 GHz table.

## Unresolved Cross-Chunk References

- The declaration of `rtw89_8852a_phy_radiob_regs[]` starts before this chunk at line 21601; this chunk only covers its tail from line 37912 through closure at line 42244.
- The exported wrapper objects for the raw arrays are after this chunk at lines 50955-51011.
- The complete `rtw89_8852a_txpwr_lmt_5g` table continues after line 45617 and closes in a later chunk.
- RU TX power limit arrays `rtw89_8852a_txpwr_lmt_ru_2g` and `rtw89_8852a_txpwr_lmt_ru_5g` are later in the same file and are referenced by `rtw89_8852a_dflt_parms`, but are not visible in this chunk.
- File-level purpose, complete default RFE parameter wiring, and final table export consistency require merging this chunk with prior and later chunks.


### chunk_98cf7e50888d_0007 lines 45618-51011

# Chunk Research: chunk_98cf7e50888d_0007

Source: `sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852a_table.c`
Line range: 45618-51011

## Scope

This chunk is the final data-and-export section of `rtw8852a_table.c`. It starts inside the already-open `rtw89_8852a_txpwr_lmt_5g` initializer, completes that 5 GHz non-RU regulatory power-limit table, defines the full 2.4 GHz and 5 GHz RU power-limit tables, and finishes by exporting the static table descriptors used by the RTW8852A chip definition.

The chunk contains no executable functions. Runtime behavior is data-driven through exported `const` objects and static arrays consumed by common RTW89 PHY/RFE code and RTW8852A RFK code.

## APIs And Exported Objects

Visible exported objects:

- `rtw89_8852a_phy_bb_table`: `struct rtw89_phy_table` wrapping `rtw89_8852a_phy_bb_regs` with `rf_path = 0` because BB programming is not RF-path-specific.
- `rtw89_8852a_phy_radioa_table`: `struct rtw89_phy_table` wrapping `rtw89_8852a_phy_radioa_regs` for `RF_PATH_A`.
- `rtw89_8852a_phy_radiob_table`: `struct rtw89_phy_table` wrapping `rtw89_8852a_phy_radiob_regs` for `RF_PATH_B`.
- `rtw89_8852a_phy_nctl_table`: `struct rtw89_phy_table` wrapping `rtw89_8852a_phy_nctl_regs` with no path-specific RF path.
- `rtw89_8852a_trk_cfg`: `struct rtw89_txpwr_track_cfg` that binds temperature/power tracking delta swing-index arrays for 2G CCK, 2G non-CCK, and 5G path A/B subbands.
- `rtw89_8852a_dflt_parms`: `struct rtw89_rfe_parms` that binds by-rate power data and 2G/5G regulatory limit tables into the default RFE parameter set.

Visible static objects:

- `rtw89_8852a_txpwr_lmt_ru_2g`: RU transmit-power limits indexed by `[ru][ntx][regulatory_domain][2g_channel_index]`.
- `rtw89_8852a_txpwr_lmt_ru_5g`: RU transmit-power limits indexed by `[ru][ntx][regulatory_domain][5g_channel_index]`.
- `rtw89_8852a_byr_table`: static `struct rtw89_txpwr_table` pointing at `rtw89_8852a_txpwr_byrate`, with loader `rtw89_phy_load_txpwr_byrate`.

The header `rtw8852a_table.h` declares the exported objects, and `rtw8852a.c` installs them into the chip-info structure through `.bb_table`, `.rf_table`, `.nctl_table`, and `.dflt_parms`.

## Table Content And State

The 5 GHz non-RU power-limit table in this chunk is an `s8` multidimensional initializer with designated entries over bandwidth, transmit-chain count, rate-section limit category, beamforming state, regulatory domain, and 5 GHz channel index. The chunk begins at line 45618 inside the `RTW89_WW` entries and continues through many domain-specific entries including `RTW89_FCC`, `RTW89_ETSI`, `RTW89_MKK`, `RTW89_IC`, `RTW89_KCC`, `RTW89_ACMA`, `RTW89_CHILE`, `RTW89_UKRAINE`, `RTW89_MEXICO`, `RTW89_CN`, `RTW89_QATAR`, and `RTW89_UK`, closing at line 47901.

`rtw89_8852a_txpwr_lmt_ru_2g` covers RU limits for 2.4 GHz channels. It includes world-wide defaults first, then regulatory-domain overrides. Values are sparse by design: unspecified elements remain zero from static initialization, and common PHY lookup code treats zero as "fall back to the WW entry" for the same channel index.

`rtw89_8852a_txpwr_lmt_ru_5g` covers RU limits for 5 GHz channel indexes. Like the 2G RU table, it is sparse and uses designated indexes rather than dense positional initialization. Repeated values encode per-domain caps across specific 5 GHz channel indexes. Large `127` entries appear frequently; based on the surrounding RTW89 power-limit code this acts as a very high signed 8-bit cap or sentinel-like permissive value, but the exact semantic label is defined outside this chunk.

The final `rtw89_8852a_dflt_parms` object wires these arrays into the RFE state:

- `.byr_tbl` points to `rtw89_8852a_byr_table`.
- `.rule_2ghz.lmt` points to `rtw89_8852a_txpwr_lmt_2g`.
- `.rule_2ghz.lmt_ru` points to `rtw89_8852a_txpwr_lmt_ru_2g`.
- `.rule_5ghz.lmt` points to `rtw89_8852a_txpwr_lmt_5g`.
- `.rule_5ghz.lmt_ru` points to `rtw89_8852a_txpwr_lmt_ru_5g`.

No dynamic state is mutated in this chunk. All objects are `const` or static `const` and are intended to live in read-only data.

## Control Flow

There is no local branching or function control flow in the chunk. The effective runtime flow is external:

1. RTW8852A chip setup references the exported PHY table descriptors.
2. Common table-loading code iterates `struct rtw89_phy_table` descriptors and writes the referenced register arrays to BB/RF/NCTL hardware.
3. Core RFE setup selects default parameters because RTW8852A has no visible `rfe_parms_conf` override in the inspected consumer.
4. `rtw89_load_txpwr_table()` loads the by-rate table via `rtw89_8852a_byr_table.load`.
5. `rtw89_phy_read_txpwr_limit()` and `rtw89_phy_read_txpwr_limit_ru()` index the `lmt` and `lmt_ru` arrays by current band, bandwidth or RU, number of TX chains, rate/BF category for non-RU limits, regulatory domain, and channel index. If a regulatory-domain entry is zero, the lookup falls back to `RTW89_WW`.
6. RTW8852A TSSI tracking code selects arrays from `rtw89_8852a_trk_cfg` according to subband and RF path.

## Dependencies

Compile-time type and dimension dependencies:

- `core.h`: `struct rtw89_phy_table`, `struct rtw89_txpwr_table`, `struct rtw89_rfe_parms`, `RTW89_2G_CH_NUM`, `RTW89_5G_CH_NUM`, `RTW89_RU_NUM`, `RTW89_NTX_NUM`, `RTW89_REGD_NUM`, regulatory-domain enum values, RF path constants, and bandwidth/rate dimensions.
- `phy.h`: `struct rtw89_txpwr_track_cfg`, `rtw89_phy_load_txpwr_byrate()`, and tracking array shape expectations.
- Earlier portions of `rtw8852a_table.c`: register arrays, by-rate table, non-RU 2G table, the start of the non-RU 5G table, and all delta swing-index arrays.
- `rtw8852a_table.h`: external declarations for the exported objects.
- `rtw8852a.c`: chip-info integration of PHY tables and default RFE parameters.
- `phy.c`: runtime lookup and fallback behavior for non-RU and RU power limits.
- `rtw8852a_rfk.c`: temperature/TSSI tracking use of `rtw89_8852a_trk_cfg`.

## Risks

- The chunk starts mid-initializer. Any per-table interpretation of early dimensions for `rtw89_8852a_txpwr_lmt_5g` depends on the declaration and earlier entries immediately before this chunk.
- Sparse designated initializers rely on zero as meaningful "not provided/fallback" data. Accidentally changing a zero into a small nonzero cap, or vice versa, changes regulatory behavior.
- RU table dimensions must stay exactly aligned with `struct rtw89_txpwr_rule_2ghz` and `struct rtw89_txpwr_rule_5ghz`; mismatched enum sizes or channel-index mappings would silently index the wrong regulatory limits.
- Values are regulatory-sensitive transmit power limits. Incorrect entries can cause underpowered operation or regulatory noncompliance.
- `127` values need consistent interpretation by consumers. If treated as an actual high cap rather than a sentinel, later min/offset conversion behavior matters.
- Exported wrapper objects reference many arrays outside this chunk. A rename or signature change in earlier chunks would break these final link points.

## Unresolved Cross-Chunk References

- The declaration and earlier body of `rtw89_8852a_txpwr_lmt_5g` begin before line 45618.
- `rtw89_8852a_txpwr_lmt_2g` is referenced by `rtw89_8852a_dflt_parms` but defined earlier.
- `rtw89_8852a_txpwr_byrate` is referenced by `rtw89_8852a_byr_table` but defined earlier.
- `rtw89_8852a_phy_bb_regs`, `rtw89_8852a_phy_radioa_regs`, `rtw89_8852a_phy_radiob_regs`, and `rtw89_8852a_phy_nctl_regs` are referenced by exported PHY descriptors but defined earlier.
- `_txpwr_track_delta_swingidx_*` arrays are referenced by `rtw89_8852a_trk_cfg` but defined earlier.
- The exact meaning of power units and special high values such as `127` is established by shared PHY/RFE conversion code and possibly firmware expectations outside this chunk.

