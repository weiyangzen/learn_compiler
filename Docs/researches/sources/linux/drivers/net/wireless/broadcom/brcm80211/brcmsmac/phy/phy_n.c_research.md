# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_n.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_6e9039b66245_0001: lines 1-4812
- chunk_776e8276b724_0002: lines 4813-13827
- chunk_c87c2d8225d8_0003: lines 13828-22856
- chunk_1bb8efdeac8d_0004: lines 22857-28571

## Synthesized Findings

### chunk_6e9039b66245_0001 lines 1-4812

# Chunk Research: chunk_6e9039b66245_0001

Source path: `sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_n.c`
Line range: 1-4812

## Scope

This chunk is the opening portion of the Broadcom `brcmsmac` N-PHY implementation file. It contains the license/header, Linux and local PHY/radio includes, register access helper macros, many N-PHY calibration/control constants, several small calibration data structs, channel information record layouts, and the first group of static channel/radio parameter tables.

The chunk has no complete runtime function definitions. Its main purpose is to define the data model and lookup tables used later by N-PHY radio/channel initialization, calibration, PAPD/TSSI/RSSI work, and PHY workarounds.

## APIs and Data Definitions

- Register helper macros:
  - `READ_RADIO_REG2`, `WRITE_RADIO_REG2`, `READ_RADIO_REG3`, `WRITE_RADIO_REG3`, `READ_RADIO_REG4`, and `WRITE_RADIO_REG4` build per-core radio register IDs from token-pasted radio family/register names and `PHY_CORE_0` versus core 1 selection.
  - `WRITE_RADIO_SYN` writes a SYN-space radio register.
  - `wlc_phy_get_papd_nphy(pi)` reads PHY register `0x1e7` and masks bits 15, 14, and 13 to report PAPD-related state.

- Constants:
  - ACI/noise thresholds and channel skip/delta constants define adjacent-channel interference handling, noise entry thresholds, CRS index increments, and CRS min power table bounds.
  - RSSI calibration constants define max reads, poll count, target values for narrowband/wideband paths, sanity bounds, sign extension with `NPHY_RSSI_SXT`, and violation predicates for NB/W1/W2.
  - IQ/PAPD/TSSI/TX filter constants define gain count, PAPD table sizes, PAPD on/off values, SROM temperature shift/offset bounds, calibration temperature delta, noise variance table lengths, tone frequencies, and filter selector IDs.
  - 5357 chip-control bits `CCTRL5357_EXTPA` and `CCTRL5357_ANT_MUX_2o3` model external PA and antenna mux flags in chipcontrol register 1.

- Structs:
  - `struct nphy_iqcal_params` holds TX LPF/GM/PGA/PAD/IPA/cal gain values plus five correction words.
  - `struct nphy_txiqcal_ladder` holds percent and gain-envelope values for TX IQ calibration laddering.
  - `struct nphy_ipa_txcalgains` wraps `struct nphy_txgains` with either explicit gains or a gain table index.
  - `struct nphy_papd_restore_state` snapshots per-core feedback mixer, VGA, internal PA, AFE control/override, power-up, attenuation, and `mm` state for PAPD restore.
  - `struct nphy_ipa_txrxgain` describes RX calibration gain programming and a TX power index.
  - `struct chan_info_nphy_2055`, `struct chan_info_nphy_radio205x`, `struct chan_info_nphy_radio2057`, `struct chan_info_nphy_radio2057_rev5`, and `struct nphy_sfo_cfg` define channel table record formats for radio PLL/SYN, logen, RX/TX tune, and PHY bandwidth values.

- Static tables:
  - IPA RX calibration gain tables are provided for 5 GHz and 2 GHz, with rev7 variants: `nphy_ipa_rxcal_gaintbl_5GHz`, `nphy_ipa_rxcal_gaintbl_2GHz`, `nphy_ipa_rxcal_gaintbl_5GHz_rev7`, and `nphy_ipa_rxcal_gaintbl_2GHz_rev7`.
  - `NPHY_IPA_REV4_txdigi_filtcoeffs` stores 7 rows of 15 TX digital filter coefficients.
  - Channel tables in this chunk include complete definitions for `chan_info_nphy_2055`, `chan_info_nphyrev3_2056`, `chan_info_nphyrev4_2056_A1`, `chan_info_nphyrev5_2056v5`, `chan_info_nphyrev6_2056v6`, `chan_info_nphyrev5n6_2056v7`, and `chan_info_nphyrev6_2056v8`.
  - `chan_info_nphyrev6_2056v11` starts at line 4675 and is only partially covered by this chunk.

## Control Flow

There is no executable C control flow in lines 1-4812. The visible control logic is macro expansion and compile-time data selection encoded for later consumers.

The radio register macros branch on `core == PHY_CORE_0` inside expression macros to choose core-0 or core-1 register namespaces. The RSSI violation macros implement threshold checks as boolean expressions. The table data itself encodes channel-specific choices that later functions use rather than computing PLL/logen/TX/RX/PHY bandwidth settings dynamically.

Later in the same source file, channel setup code selects among these static channel tables based on N-PHY revision and radio revision, then scans for a matching `chan` entry and applies its register fields. That use site is outside this chunk.

## State and Data Model

The chunk models hardware state rather than mutable software-owned state:

- Radio register identity is represented by token-pasted constants from radio family, register space, core, and register name.
- Calibration state includes RSSI target/sanity thresholds, RX IQ calibration gain stepping states, PAPD restore snapshots, TX digital filter coefficients, and IPA RX calibration gain rows.
- Channel state is represented by dense per-channel records. Each record begins with channel number and frequency, followed by radio-family-specific programming values and six PHY bandwidth fields.
- The channel tables cover 5 GHz channels such as 184-228 and 32-182 plus 2.4 GHz channels 1-14. The exact register values vary by radio revision table.

Most arrays are `static const`, making them internal to this translation unit and immutable. A few fields and constants use plain integer literals whose semantic names are only recoverable from the struct member order.

## Dependencies

- Linux headers provide basic kernel types and helpers: `linux/kernel.h`, `linux/delay.h`, and `linux/cordic.h`.
- Local Broadcom/mac80211 driver headers provide hardware IDs, chipcommon/PMU/D11 definitions, PHY shim/public/private types, radio accessors, register constants, PHY tables, and SoC helpers.
- Macros and table layouts depend on external definitions including `read_radio_reg`, `write_radio_reg`, `read_phy_reg`, `PHY_CORE_0`, `NREV_GE`, `struct brcms_phy`, `struct nphy_txgains`, and radio/register constants from `phyreg_n.h`, `phytbl_n.h`, and `phy_radio.h`.
- The static channel tables are consumed later by channel lookup and channel programming functions in this same file, especially the code around channel table selection and 2055/2056 channel setup outside this chunk.

## Risks

- The channel tables are large positional initializers. Any struct field reorder, omitted literal, or copied row error would silently program wrong PLL/logen/RX/TX/PHY bandwidth registers.
- The chunk boundary cuts through `chan_info_nphyrev6_2056v11`; analyzing or moving only this range as a standalone C fragment would produce incomplete data and invalid syntax.
- The register helper macros rely on token pasting and unparenthesized `pi` use in the called accessors. They are convenient but brittle if called with unexpected tokens or expressions with side effects.
- Several constants are hardware-tuned magic values. Changing thresholds, PAPD masks, filter coefficients, or channel rows without hardware validation can degrade radio sensitivity, calibration stability, power control, or regulatory channel behavior.
- The `unknown` member in `struct chan_info_nphy_2055` shows that at least one field lacks an explicit semantic name in this source, increasing risk for future maintenance or table generation.

## Unresolved Cross-Chunk References

- `chan_info_nphyrev6_2056v11` starts in this chunk at line 4675 but continues past line 4812; its remaining channel rows and closing initializer are outside this chunk.
- `struct chan_info_nphy_radio2057`, `struct chan_info_nphy_radio2057_rev5`, and `struct nphy_sfo_cfg` are defined here, but their large 2057/SFO table users appear after this chunk.
- Runtime consumers of the tables and macros, including channel table selection, radio programming, calibration routines, and workarounds, are outside this chunk.
- The actual definitions for radio register constants, PHY register constants, `struct brcms_phy`, `struct nphy_txgains`, and low-level register access functions are in included headers or other source chunks.


### chunk_776e8276b724_0002 lines 4813-13827

# Chunk Research: chunk_776e8276b724_0002

Source path: `sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_n.c`
Line range: 4813-13827

## Scope

This chunk is a data-heavy middle section of `phy_n.c`. It starts inside the `chan_info_nphyrev6_2056v11` channel table, continues through N-PHY 2057 channel tables, radio default-register tables for 2055/2056/2057 radios, IQ calibration gain parameters, transmit-power-control gain tables, PAPD gain-delta tables, and ends inside the later `nphy_tpc_txgain_rev3` table. No function bodies are defined in this line range.

## APIs And Data Surfaces

- `chan_info_nphyrev6_2056v11[]` tail: remaining `struct chan_info_nphy_radio205x` rows for radio 2056 rev11 channel/frequency-dependent synthesizer, RX/TX, and PHY bandwidth settings. The table starts before this chunk, so this chunk alone does not show its declaration.
- `chan_info_nphyrev7_2057_rev4[]`, `chan_info_nphyrev8_2057_rev7[]`, and `chan_info_nphyrev8_2057_rev8[]`: `struct chan_info_nphy_radio2057` channel tables for 2057 radio revisions. Entries pair channel/frequency with PLL, logen, TX mixer/PAD/PGA/LNA, and PHY bandwidth values.
- `chan_info_nphyrev8_2057_rev5[]` and `chan_info_nphyrev9_2057_rev5v1[]`: `struct chan_info_nphy_radio2057_rev5` channel tables for radiorev 5 variants. These use a reduced 2 GHz-oriented field layout compared with `struct chan_info_nphy_radio2057`.
- `regs_2055[]`: `struct radio_regs` default radio register values for 2055, with per-band `init_a`/`init_g` and `do_init_a`/`do_init_g` flags.
- `regs_SYN_2056*[]`, `regs_TX_2056*[]`, and `regs_RX_2056*[]`: per-revision `struct radio_regs` defaults for 2056 SYN/TX/RX register spaces. The chunk covers base, A1, rev5, rev6, rev7, rev8, and rev11 variants.
- `regs_2057_rev4[]`, `regs_2057_rev5[]`, `regs_2057_rev5v1[]`, `regs_2057_rev7[]`, and `regs_2057_rev8[]`: `struct radio_20xx_regs` all-band default register lists for 2057 revisions.
- `nphy_def_lnagains[]`, `nphy_lnagain_est0[]`, and `nphy_lnagain_est1[]`: static LNA gain and estimate constants.
- `tbl_iqcal_gainparams_nphy[2][NPHY_IQCAL_NUMGAINS][8]`: IQ calibration lookup rows by band. Rows map a packed gain index to `txgm`, `pga`, `pad`, and four `ncorr` values.
- `nphy_tpc_txgain[]`, `nphy_tpc_loscale[]`, and many `nphy_tpc_txgain_ipa*[]` arrays: transmit power control gain encodings for non-IPA and IPA cases, split by PHY/radio revision and 2 GHz/5 GHz band.
- PAPD-related tables: `nphy_papd_pga_gain_delta_ipa_2g[]`, `nphy_papd_pga_gain_delta_ipa_5g[]`, `nphy_papd_padgain_dlt_2g_2057rev*[]`, `nphy_papd_pgagain_dlt_5g_2057*[]`, `pad_gain_codes_used_2057rev*[]`, `pad_all_gain_codes_2057[]`, `pga_all_gain_codes_2057[]`, and `nphy_papd_scaltbl[]`.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is table-driven from later code:

- `wlc_phy_radio_init_2057()` selects one `regs_2057_rev*` table by `phy_rev`, `radiorev`, and `radiover`, then passes it to `wlc_phy_init_radio_regs_allbands()`.
- `wlc_phy_radio_init_2056()` selects matching `regs_SYN_2056*`, `regs_TX_2056*`, and `regs_RX_2056*` tables, then initializes SYN, TX0, TX1, RX0, and RX1 radio spaces through `wlc_phy_init_radio_regs()`.
- `wlc_phy_chan2freq_nphy()` selects one channel table by PHY/radio revision, linearly searches by channel, returns a matching row pointer, and exposes frequency for range classification.
- `wlc_phy_chanspec_radio2056_setup()` and `wlc_phy_chanspec_radio2057_setup()` consume channel-table row fields and write them into radio registers.
- `wlc_phy_get_ipa_gaintbl_nphy()` selects one `nphy_tpc_txgain_ipa*` table based on band, PHY revision, radio revision, and chip id.
- IQ calibration setup later searches `tbl_iqcal_gainparams_nphy` for a packed gain index and copies row fields into calibration parameters.

## State And Mutability

Most channel tables are `static const`, meaning they should live as immutable calibration data. Many register and gain tables are only `static` without `const`, despite being used as defaults or lookup data. In this chunk, mutable static arrays include `regs_2055`, most 2056 register tables, all 2057 register tables, `nphy_tpc_txgain_ipa*`, PAPD delta/code tables, and `nphy_papd_scaltbl`.

The radio register arrays use an explicit `{0xFFFF, ...}` sentinel consumed by the radio initialization helpers. The channel tables do not use a sentinel; consumers rely on `ARRAY_SIZE()` from the selected compile-time array. TPC and PAPD tables also have no visible sentinel in this chunk; consumers must use fixed expected lengths or implicit index ranges.

## Dependencies

- Struct layouts come from earlier in `phy_n.c`: `struct chan_info_nphy_radio205x`, `struct chan_info_nphy_radio2057`, and `struct chan_info_nphy_radio2057_rev5`.
- `struct radio_regs` and `struct radio_20xx_regs` are declared in `phy_int.h`.
- Register initialization depends on `wlc_phy_init_radio_regs()` and `wlc_phy_init_radio_regs_allbands()` in `phy_cmn.c`, plus low-level `write_radio_reg()` and radio register address macros.
- Table selection depends on PHY/radio revision macros and fields such as `NREV_IS`, `NREV_GE`, `pi->pubpi.phy_rev`, `pi->pubpi.radiorev`, `pi->pubpi.radiover`, `CHSPEC_IS2G`, `CHSPEC_IS5G`, and chip ids such as `BCMA_CHIP_ID_BCM47162`.
- Calibration and power-control consumers depend on constants such as `NPHY_IQCAL_NUMGAINS`, `NPHY_TBL_ID_CORE*TXPWRCTL`, PAPD/TPC register encodings, and board/chip flags outside this chunk.

## Risks

- Several default-register tables are mutable static data. Accidental writes through non-const pointers would globally change later radio initialization behavior.
- The radio init helpers depend on the `0xFFFF` sentinel. A missing or misplaced sentinel in any register table would make initialization walk past the table.
- Channel table consumers linearly search by `chan` and fail if no row matches. Missing channel rows or duplicate rows can cause setup failure or ambiguous calibration.
- `wlc_phy_radio_init_2057()` appears to pass the selected pointer to `wlc_phy_init_radio_regs_allbands()` without a local null check; unsupported revision combinations could become a null dereference unless guarded by callers or unreachable hardware IDs elsewhere.
- The chunk starts and ends inside larger tables, so standalone review cannot validate the full declaration or full length of `chan_info_nphyrev6_2056v11` and `nphy_tpc_txgain_rev3`.
- Encoded `u32` TPC words are opaque in this chunk. Without decode helpers or field masks, it is hard to audit whether entries are monotonic, have legal gain-code fields, or match the hardware revision they target.

## Unresolved Cross-Chunk References

- The beginning of `chan_info_nphyrev6_2056v11[]` is before line 4813; full row count and declaration context require the previous chunk.
- The remainder of `nphy_tpc_txgain_rev3[]` and subsequent non-IPA/EPA gain tables continue after line 13827.
- The primary consumers are after this chunk: radio init around lines 19731-20035, channel table selection/application around lines 20222-20880, TX power table selection around line 17771, and IQ calibration lookup around line 23414.
- Macro definitions, register address constants, and `brcms_phy`/`pubpi` state layout are outside this chunk and are needed to decode every field semantically.


### chunk_c87c2d8225d8_0003 lines 13828-22856

# Chunk Research: chunk_c87c2d8225d8_0003

Source path: `sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_n.c`
Line range: 13828-22856

## Scope And Boundary

This chunk begins inside the NPHY transmit-gain table block. The first visible table is the tail of a prior array followed by additional static TX gain tables for high-power EPA and 2057 radio revisions. The chunk then covers most of the NPHY attach, table initialization, radio initialization, channel programming, RSSI selection, temperature sensing, and calibration helper code. It ends inside `wlc_phy_rssi_cal_nphy_rev2()`, after the routine has saved state and started VCM polling, but before its restore/cache path.

## APIs And Entry Points

- `wlc_phy_bist_check_phy()` validates PHY BIST signatures for NPHY revisions below 16 and returns success immediately for rev 16+.
- `wlc_phy_table_write_nphy()` and `wlc_phy_table_read_nphy()` are small exported wrappers around `wlc_phy_write_table_nphy()` and `wlc_phy_read_table_nphy()` using a local `struct phytbl_info`.
- `wlc_phy_nphy_tkip_rifs_war()` programs TX MAC holdoff/delay values for RIFS mode and mirrors the selected state into `pi->sh->_rifs_phy`.
- `wlc_phy_attach_nphy()` initializes NPHY software state, selects function pointers (`init`, `calinit`, `chanset`, `txpwrrecalc`), reads SROM power/FEM data, and declares hardware TX power-control capability when available.
- `wlc_phy_init_nphy()` is the central NPHY init path for this chunk. It downloads/initializes PHY tables, clears override registers, applies workarounds, configures digital filters, performs radio sequence transitions, initializes TX power control, runs or restores RSSI/IQ calibration, and applies spur/channel-specific workarounds.
- `wlc_phy_pa_override_nphy()`, `wlc_phy_stf_chain_upd_nphy()`, `wlc_phy_rxcore_setstate_nphy()`, `wlc_phy_rxcore_getstate_nphy()`, `wlc_phy_switch_radio_nphy()`, `wlc_phy_chanspec_set_nphy()`, `wlc_phy_antsel_init()`, `wlc_phy_classifier_nphy()`, `wlc_phy_force_rfseq_nphy()`, `wlc_phy_rssisel_nphy()`, `wlc_phy_poll_rssi_nphy()`, `wlc_phy_tempsense_nphy()`, and `wlc_phy_radio205x_vcocal_nphy()` are externally visible control/calibration helpers in this range.
- Static helpers include BPHY init, static/volatile table download, SROM TX power extraction, MIMO preamble setup, IPA/extPA digital filter programming, RF sequence table editing, RF control override mapping, gain-control workarounds, TSSI setup, TX power-control table setup, calibration save/restore, spur adjustments, radio pre/init/postinit paths for 2055/2056/2057, channel-to-frequency lookup, and RSSI calibration for rev3 plus the start of rev2.

## Control Flow

- Attach flow:
  - `wlc_phy_attach_nphy()` sets revision-dependent flags such as `phyhang_avoid`, spur workarounds, preamble override, TX/RX chain defaults, multiphase calibration state, gain-boost defaults, and `radio_is_on`.
  - It calls `wlc_phy_txpwrctrl_config_nphy()` to select `PHY_TPC_HW_ON` or `PHY_TPC_HW_OFF`, then reads SROM FEM and power-detector values through `wlc_phy_txpwr_srom_read_nphy()` and `wlc_phy_txpwr_srom_read_ppr_nphy()`.
- PHY init flow:
  - `wlc_phy_init_nphy()` asserts measurement hold when not scanning, applies chip/package board workarounds, computes whether internal TX IQ/LO calibration is usable, and calls `wlc_phy_tbl_init_nphy()`.
  - It clears PHY/RF override registers, sets baseline thresholds and timing registers, updates STF chain state, applies IPA/extPA filter coefficients, then calls `wlc_phy_workarounds_nphy()`.
  - It resets CCA, toggles PA override while forcing RF sequences, initializes BPHY tables for 2 GHz, disables hardware TX power control temporarily, fixes power, measures idle TSSI, programs power-control estimator/offset/gain tables, and restores selected RX core state.
  - It either runs RSSI calibration or restores cached RSSI calibration, then either performs IQ/LO calibration and saves it or restores a cached calibration.
  - It fills TX power-control IQ/LO coefficient regions, restores hardware TX power control state, reapplies TKIP/RIFS workaround, tunes TX LPF bandwidth, and applies spur workaround state.
- Workaround flow:
  - `wlc_phy_workarounds_nphy()` disables CCK classifier in 5 GHz and enables it in 2 GHz, optionally enters carrier-search avoidance, forces ADC IQ flip bits, and dispatches to rev7, rev3, or rev1 workaround families.
  - `wlc_phy_workarounds_nphy_gainctrl()` is the common gain-table selector. For rev7+ it delegates to 2057-specific routines; for rev3-6 it selects LNA/TIA/RFSEQ gain codes by PHY revision, radio revision, band, external LNA flags, and SROM `triso`; for rev0-2 it programs older HPF/gain tables and update-gain RF sequence entries.
- Radio/channel flow:
  - `wlc_phy_switch_radio_nphy()` chooses 2057 for rev7+, 2056 for rev3-6, and 2055 for older NPHY. Power-off behavior is only implemented for rev3-6 and rev8+ in this chunk.
  - `wlc_phy_chanspec_set_nphy()` resolves the channel table with `wlc_phy_chan2freq_nphy()`, updates the chanspec and MAC bandwidth, selects primary sideband bits, programs the appropriate radio table, then calls `wlc_phy_chanspec_nphy_setup()` for PHY bandwidth, classifier, spuravoid PLL, CCA reset, and spur workarounds.
- RSSI/temperature flow:
  - `wlc_phy_rssisel_nphy()` routes requested RSSI source (`NB`, `W1`, `W2`, `IQ`, TSSI, etc.) to RF/AFE registers using two separate paths for rev3+ and rev0-2.
  - `wlc_phy_poll_rssi_nphy()` saves RSSI/AFE/RF override state, selects the RSSI source, samples RSSI registers `nsamps` times, accumulates signed 6-bit lane values into four accumulators, packs a byte-per-lane return value, then restores all saved state.
  - `wlc_phy_tempsense_nphy()` uses different sequences for 2057/rev7+, 2056/rev3-6, and 2055/rev0-2. It saves radio/PHY state, uses IQ RSSI polling against temperature-sense configurations, computes a temperature estimate, restores saved registers/tables, and applies `pi->phy_tempsense_offset`.

## State And Data Mutated

- `struct brcms_phy` fields initialized or updated here include `phyhang_avoid`, spur workaround flags, `n_preamble_override`, `nphy_txrx_chain`, `phy_scraminit`, `nphy_rxcalparams`, `nphy_perical`, `mphase_cal_phase_id`, `mphase_txcal_numcmds`, `nphy_gain_boost`, `nphy_elna_gain_config`, `radio_is_on`, `nphy_txpwrindex[]`, `nphy_txpwrctrl`, `phy_5g_pwrgain`, `hwpwrctrl_capable`, SROM FEM fields, per-band power offsets, per-core power detector coefficients, idle TSSI, temperature thresholds, and calibration temperature delta.
- Calibration caches are populated/restored through `pi->rssical_cache` and `pi->calibration_cache`, with separate 2 GHz and 5 GHz slots and per-band chanspec validity markers (`nphy_rssical_chanspec_*`, `nphy_iqcal_chanspec_*`).
- Spur/temporary adjustment state is tracked through `nphy_anarxlpf_adjusted`, `nphy_noisevars_adjusted`, `nphy_saved_noisevars`, `nphy_crsminpwr_adjusted`, and `nphy_crsminpwr[]`.
- RX chain state is mirrored into `pi->sh->phyrxchain`; `wlc_phy_rxcore_setstate_nphy()` may also edit RFSEQ table entry 80+ and `pi->rx2tx_biasentry` when one RX core is disabled.
- Many routines save and restore PHY/radio registers around intrusive operations, especially RSSI polling, temperature sensing, TX gain calibration, RSSI calibration, and PA overrides.
- Static data in this chunk includes antenna-switch LUTs, TX gain tables, revision-specific gain arrays, RF sequence event/delay arrays, aux ADC settings, channel tables referenced by pointer, and digital filter coefficient tables defined in another part of the file.

## Dependencies

- Hardware access primitives: `read_phy_reg()`, `write_phy_reg()`, `mod_phy_reg()`, `or_phy_reg()`, `and_phy_reg()`, `read_radio_reg()`, `write_radio_reg()`, `mod_radio_reg()`, `or_radio_reg()`, `and_radio_reg()`, `WRITE_RADIO_REG2/3/4()`, `READ_RADIO_REG3()`, `bcma_read/write/mask/set*()`, and `wlapi_bmac_*()` calls.
- PHY/radio revision macros and chanspec helpers drive most branches: `NREV_GE/GT/LE/LT/IS`, `D11REV_IS`, `PHY_IPA`, `ISNPHY`, `CHSPEC_IS2G/5G/20/40`, `CHSPEC_CHANNEL`, `CHSPEC_BW`, `CHSPEC_SB_UPPER`, and `CHAN5G_FREQ`.
- SROM and board configuration dependencies include `pi->d11core->bus->sprom`, `pi->sh->boardflags`, `pi->sh->boardflags2`, `pi->sh->sromrev`, chip/package IDs, FEM fields, antenna availability, temp thresholds, and power detector coefficients.
- Table and register constants such as `NPHY_TBL_ID_*`, `RADIO_2055_*`, `RADIO_2056_*`, `RADIO_2057_*`, `MCTL_*`, `BPHY_*`, RFSEQ commands/status bits, RSSI selection constants, and power-table index constants are defined outside this chunk.
- Several called routines are outside this line range, including `wlc_phy_write_table_nphy()`, `wlc_phy_read_table_nphy()`, `wlc_phy_txpwr_apply_nphy()`, `wlc_phy_txpower_ipa_upd()`, `wlc_phy_txpwr_apply_nphy()`, `wlc_phy_txpwrctrl_enable_nphy()`, `wlc_phy_txpwr_fixpower_nphy()`, `wlc_phy_txpwr_index_nphy()`, `wlc_phy_tx_tone_nphy()`, `wlc_phy_stopplayback_nphy()`, `wlc_phy_est_tonepwr_nphy()`, `wlc_phy_rx_iq_coeffs_nphy()`, `wlc_phy_cal_txiqlo_nphy()`, `wlc_phy_cal_rxiq_nphy()`, `wlc_phy_get_tx_gain_nphy()`, `wlc_phy_cal_perical()`, `wlc_phy_cal_perical_mphase_restart()`, `wlc_phy_rssi_cal_nphy()`, and `wlc_phy_chanspec_radio_set()`.

## Risks And Fragile Areas

- The chunk is dominated by magic register/table constants. Incorrect revision, radio revision, band, or board-flag selection can silently program incompatible radio settings.
- Several routines temporarily override RF/AFE state and rely on complete restoration. Early returns after `WARN()` or timeout paths are present in calibration routines and can leave partial hardware state if callers do not reinitialize.
- `wlc_phy_chan2freq_nphy()` sets `*f = WL_CHAN_FREQ_RANGE_2G` on failure even though callers treat `freq` as MHz; current callers return on failure except `wlc_phy_get_chan_freq_range_nphy()`, which ignores the boolean and can classify a failed 5 GHz lookup as high-band due to the sentinel mismatch.
- `wlc_phy_rssisel_nphy()` and RF override helpers have separate rev7, rev3-6, and legacy register maps. Fields with unsupported masks set `addr = 0xffff`, but enable bits may still be changed before value writes are skipped.
- `wlc_phy_poll_rssi_nphy()` returns packed 8-bit lane values while also filling full accumulated `s32` sums. Callers must know whether they want the packed byte return or the accumulator buffer.
- TX power-control setup computes table entries from SROM coefficients and target power. Bad SROM coefficients, denominator edge cases, or unexpected `tx_power_max` values can skew all hardware TX power estimation tables.
- RX-core disable handling rewrites an RFSEQ command to `NOP` and later restores it using `pi->rx2tx_biasentry`; stale state across table reinitialization could restore the wrong entry if not reset elsewhere.
- The temperature-sense rev7 path saves register `0x345` but restores it from `RfctrlMiscReg5_save`, not a distinct `RfctrlMiscReg6_save` value in the visible code. This looks suspicious and should be checked against adjacent history or vendor source.
- `wlc_phy_chanspec_radio2056_setup()` indexes `regs_SYN_2056_ptr[0x49 - 2]` after revision selection. Unsupported radio revisions return earlier in radio init but this helper depends on a valid pointer from its local switch.
- `wlc_phy_init_nphy()` writes TX power gain tables from `tx_pwrctrl_tbl` without a visible null check after revision/radio selection. Unsupported combinations could dereference `NULL`.

## Unresolved Cross-Chunk References

- The TX gain table that starts before line 13828 is incomplete in this chunk; its name and selection context must be resolved from the previous chunk.
- Declarations of most static tables and constants used here, including `mimophytbl_info_*`, channel info arrays, radio register init arrays, digital filter coefficients, noise variance tables, and PAPD gain delta tables, are outside this chunk.
- The public wrapper `wlc_phy_rssi_cal_nphy()` is called in `wlc_phy_init_nphy()` but is not visible here; it presumably dispatches to `wlc_phy_rssi_cal_nphy_rev3()` or `wlc_phy_rssi_cal_nphy_rev2()`.
- `wlc_phy_rssi_cal_nphy_rev2()` continues past line 22856. This report covers only its setup, state save, power-up/selector setup, offset reset, and start of VCM polling; final offset computation, restoration, and cache update are unresolved in the next chunk.
- Several important calibration and TX power routines called from `wlc_phy_init_nphy()` are outside this range, so end-to-end calibration success criteria and cache lifetimes require cross-chunk review.


### chunk_1bb8efdeac8d_0004 lines 22857-28571

# Chunk Research: chunk_1bb8efdeac8d_0004

Source path: `sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_n.c`
Line range: 22857-28571

## Scope

This chunk covers a large N-PHY calibration and TX power-control section of `phy_n.c`. It begins inside the tail of `wlc_phy_rssi_cal_nphy_rev2()`, after RSSI calibration setup has already selected RSSI mode and initialized local state, and ends at the complete definition of `wlc_phy_stay_in_carriersearch_nphy()`.

The main areas covered are:

- RSSI calibration dispatch and RX-header RSSI computation.
- Sample-table tone generation/playback and playback cleanup.
- TX gain extraction and TX IQ/LO calibration setup, execution, coefficient persistence, and cleanup.
- IPA PAPD calibration setup, gain search, epsilon smoothing/offset programming, and recalibration trigger.
- RX IQ calibration for rev2 and rev3+ N-PHY paths, including radio/PHY setup, gain-control loops, RC sweep, IQ estimate, and compensation writes.
- Fixed/manual TX power index programming, SROM power-limit table derivation, and hardware TX power-control enable/disable.
- Carrier-search/deaf-mode helper used as a nesting guard around many register/table mutations.

## APIs and Entry Points

Externally visible functions in this chunk include:

- `wlc_phy_rssi_cal_nphy(struct brcms_phy *pi)`: selects rev3+ RSSI calibration or runs rev2 narrowband and wideband RSSI calibration modes.
- `wlc_phy_rssi_compute_nphy(struct brcms_phy *pi, struct d11rxhdr *rxh)`: extracts signed per-core RSSI from D11 RX status fields and merges according to `pi->sh->rssi_mode`.
- `wlc_phy_tx_tone_nphy(...)` and `wlc_phy_stopplayback_nphy(...)`: create/play sample tones and stop either sample playback or IQLO calibration playback.
- `wlc_phy_get_tx_gain_nphy(struct brcms_phy *pi)`: returns current target TX gain fields from RFSEQ state or TX power-control tables.
- `wlc_phy_est_tonepwr_nphy(...)`: estimates tone power through TSSI RSSI polling and TX power-control tables.
- `wlc_phy_cal_perical_nphy_run(struct brcms_phy *pi, u8 caltype)`: high-level periodic calibration orchestrator for TX IQ/LO, PAPD, RX IQ, RSSI, idle TSSI, coefficient setup, and save/restore.
- `wlc_phy_cal_txiqlo_nphy(...)`: performs TX IQ/LO calibration, either full or recalibration, including multiphase operation.
- `wlc_phy_rx_iq_coeffs_nphy(...)`, `wlc_phy_rx_iq_est_nphy(...)`, and `wlc_phy_cal_rxiq_nphy(...)`: RX IQ coefficient read/write, hardware IQ estimate, and rev-selecting RX IQ calibration wrapper.
- `wlc_phy_txpwr_fixpower_nphy(...)`: forces a fixed TX power index/gain into PHY/radio tables.
- `wlc_phy_ofdm_to_mcs_powers_nphy(...)`, `wlc_phy_mcs_to_ofdm_powers_nphy(...)`, and `wlc_phy_txpwr_apply_nphy(...)`: populate per-rate SROM max-power arrays from SROM offsets.
- `wlc_phy_txpower_recalc_target_nphy(...)`: recomputes target TX power tables and re-enables current TPC mode, with MAC PHY lock handling for D11 corerev 11/12.
- `wlc_phy_txpwr_idx_get_nphy(...)`, `wlc_phy_txpwr_papd_cal_nphy(...)`, `wlc_phy_txpwrctrl_enable_nphy(...)`, `wlc_phy_txpwr_index_nphy(...)`, and `wlc_phy_txpower_sromlimit_get_nphy(...)`: TX power index reporting, PAPD recal trigger, TPC mode control, manual per-core power-index programming, and SROM limit lookup.
- `wlc_phy_stay_in_carriersearch_nphy(...)`: nested helper that disables normal classifier/clip behavior and resets CCA while calibration code makes disruptive PHY/radio changes.

Important static helpers include sample-table loading/generation/running, TX power-control gain-table selection, IQ calibration gain parameter construction, TX/RX calibration radio and PHY setup/cleanup, PAPD helper routines `wlc_phy_a1_nphy()` through `wlc_phy_a4()`, RX calibration gain control, and pre-rev7 RC sweep.

## Control Flow

The chunk starts in the rev2 RSSI calibration tail. For each VCM candidate and result index, it polls RSSI, chooses the VCM closest to the target code, calculates rounded fine digital offsets, writes offsets with `wlc_phy_scale_offset_rssi_nphy()`, restores radio/PHY RSSI selectors, RF control state, classifier/clip state, and resets CCA. `wlc_phy_rssi_cal_nphy()` then dispatches to the rev3 path for `phy_rev >= 3`, or runs rev2 calibration for NB, W1, and W2 RSSI modes.

Tone playback is a three-stage flow. `wlc_phy_gen_load_samples_nphy()` computes a CORDIC tone buffer sized from channel bandwidth or DAC test mode, scales samples by `max_val`, and calls `wlc_phy_loadsampletable_nphy()` to pack 10-bit I/Q values into `NPHY_TBL_ID_SAMPLEPLAY`. `wlc_phy_runsamples_nphy()` optionally saves/modifies BB multiplier table entry 87, overrides LPF bandwidth control for rev7+, programs sample-count/loop/wait registers, starts either IQ mode or sample playback command mode, waits for RFSEQ activity to clear, and restores RFSEQ core-active override. `wlc_phy_tx_tone_nphy()` combines generation and execution; `wlc_phy_stopplayback_nphy()` stops playback or IQLO calibration, restores saved BB multiplier state, and releases any LPF override.

TX gain handling branches on hardware TPC state. When TPC is off, `wlc_phy_get_tx_gain_nphy()` reads RFSEQ table entries at `0x110` and decodes bitfields by PHY revision. When TPC is on, it reads current base indexes from PHY regs `0x1ed/0x1ee`, selects a TPC gain table according to IPA/non-IPA, band, PHY rev, radio rev, and external PA SROM flags, then decodes packed table fields into `struct nphy_txgains`. `wlc_phy_iqcal_gainparams_nphy()` turns that gain into calibration gain words and `ncorr[]` values; rev3+ paths use direct fields and default `0x79` correction values, while older revs look up `tbl_iqcal_gainparams_nphy`.

TX IQ/LO calibration is staged by `wlc_phy_cal_txiqlo_nphy()`. It enters carrier-search hold, temporarily disables `pi->phyhang_avoid` for rev4+, saves RFSEQ gains, computes per-core calibration gains, applies TX calibration radio/PHY setup, writes IQ/LO ladder tables as needed, starts a tone, seeds coefficient table entries from either saved best coefficients or zero start coefficients, then iterates a revision/fullcal-specific command list. For each command it sets `NPHY_N_GCTL`/`ncorr`, may zero DIQ start, runs the hardware command through register `0xc0`, copies result coefficients from table offset 96 back to offset 64, and records either final best coefficients or multiphase intermediate coefficients. Cleanup stops playback, clears IQLO command state, restores PHY/radio setup, restores RFSEQ gains, optionally runs the old TX IQ workaround, restores `phyhang_avoid`, and leaves carrier-search hold.

`wlc_phy_cal_perical_nphy_run()` is the high-level periodic calibration state machine. It exits early if muted, decides full versus partial calibration from `caltype`, channel changes, and override state, handles multiphase restart conditions, suspends MAC, enters PHY register access, snapshots original power indexes/gains at initial phases, turns TPC off, optionally initializes antenna selection, and either performs one-shot calibration or advances a multiphase state. The one-shot path runs precal TX gain for rev3+, TX IQ/LO calibration, optional IPA PAPD calibration, RX IQ calibration, calibration save, TX power-control coefficient setup, optional RSSI calibration, idle TSSI/power setup on first association/full override, and rev3+ VCO calibration. The multiphase path advances through INIT, TXPHASE0-5, PAPDCAL, RXCAL, RSSICAL, and IDLETSSI, honoring `radar_percal_mask` by setting `pi->nphy_rxcal_active`. At exit it restores TX gains/power indexes as needed, re-enables the saved TPC mode, exits PHY register access, and enables MAC.

PAPD calibration is driven by `wlc_phy_a4()`. It skips when `pi->nphy_papd_skip` is set, suspends MAC if necessary, enters carrier-search hold, records last calibrated TPC indexes and timestamps, disables TPC, writes scalar tables, clears epsilon tables, restores IPA TX digital filters, saves BB multiplier, and per core calls `wlc_phy_papd_cal_setup_nphy()`. The setup path is revision-specific: rev7+ uses 2057 RF control overrides and TX/RX coupler registers, while earlier rev3-6 uses 2056 RF overrides and feedback mixer/PA registers. It starts a 4 MHz tone and enables PAPD compensation on the active core. Gain search in `wlc_phy_a3_nphy()` repeatedly calls `wlc_phy_a2_nphy()` in gain-control mode, reads epsilon table entry 63, and searches until saturation changes or bounds are reached. `wlc_phy_a2_nphy()` runs the hardware PAPD capture with selected gain, BB multipliers, thresholds, table writes, optional smoothing through `wlc_phy_a1_nphy()`, and restoration of rev7 TX gain override. `wlc_phy_a4()` then computes per-core epsilon offsets from revision/band/gain delta tables, enables PAPD compensation, restores TX filters and TPC, and replays saved manual TX indexes when TPC was off.

RX IQ calibration has separate rev3+ and rev2 paths. The rev3+ path saves BB config and RFSEQ gains, applies per-core calibration RFSEQ gains, gets active RX core state, then for each RX core runs PHY and radio setup, optional RX IQ compensation calibration, optional RC sweep on pre-rev7 core 1 for cal types 1/2, cleanup, and RFSEQ reset. RC sweep is skipped entirely on rev7+, otherwise it programs 2056 TX/RX LPF RCCAL overrides, PHY filter registers, RF control overrides, measures reference and target tones, binary-searches RCCAL, clamps the result by bandwidth, writes the chosen LPC value, and restores saved state. The rev2 path uses 2055 coupling registers and a four-pass RX-gain search over LNA/HPF presets before calculating compensation. `wlc_phy_cal_rxiq_nphy()` forces cal type 0 on rev7+, then dispatches to rev3 or rev2 implementation.

TX power-control code has three related flows. `wlc_phy_txpwrctrl_enable_nphy()` turns TPC off by saving current indexes, zeroing portions of the core TX power-control tables, clearing enable bits in `0x1e7`, forcing AFE control override, and applying older IQ swap workarounds; when enabling, it writes adjusted power tables, sets TPC bits, applies 5G starting indexes, restores saved current indexes when valid, clears AFE overrides, and disables IPA RF power offset override bits. `wlc_phy_txpwr_index_nphy()` manually applies or restores a per-core TX power index by disabling TPC, reading packed gain/IQ/LO entries from table offsets 192/320/448, programming DAC gain, RFSEQ gain, BB multiplier, optional calibration coefficients, optional IPA RF power offset, and restoring the prior TPC state. `wlc_phy_txpwr_fixpower_nphy()` chooses default indexes from SROM/channel/revision, writes internal index state, decodes gain tables, and directly programs per-core fixed gain state.

SROM power limits are derived in `wlc_phy_txpwr_apply_nphy()`. It iterates 2G, 5G mid, 5G low, and 5G high groups, chooses the minimum per-core max power and corresponding OFDM/MCS offset arrays, converts nibbles to quarter-dBm-like max-rate entries by subtracting `2 * offset`, maps OFDM powers to MCS SISO and MCS powers back to OFDM CDD/SISO groups, applies CDD/STBC/BW40 offsets for rev3+, handles reinterpretation of 40 MHz MCS offsets or falls back to copying 20 MHz entries, and sets MCS32 from the 40 MHz CDD first rate. `wlc_phy_txpower_sromlimit_get_nphy()` later selects the proper computed array by channel frequency range.

## State Mutated

This chunk mutates many `struct brcms_phy` fields:

- Calibration timestamps and flags: `nphy_perical_last`, `nphy_txiqlocal_chanspec`, `nphy_txiqlocal_coeffsvalid`, `first_cal_after_assoc`, `nphy_rxcal_active`, `nphy_force_papd_cal`, `nphy_papd_last_cal`, `nphy_papd_recal_counter`, `nphy_papdcomp`, `nphy_anarxlpf_adjusted`.
- Multiphase state: `mphase_cal_phase_id`, `mphase_txcal_cmdidx`, `mphase_txcal_bestcoeffs`, `nphy_cal_target_gain`, `nphy_cal_orig_pwr_idx`, `nphy_cal_orig_tx_gain`.
- Saved register/table slots: `tx_rx_cal_radio_saveregs[]`, `tx_rx_cal_phy_saveregs[]`, `nphy_bb_mult_save`, `nphy_sample_play_lpf_bw_ctl_ovr`.
- TX/RX calibration results: `nphy_txiqlocal_bestc[]`, `nphy_papd_tx_gain_at_last_cal[]`, `nphy_papd_cal_gain_index[]`, `nphy_papd_epsilon_offset[]`, `nphy_rccal_value`, `nphy_rxcal_pwr_idx[]`.
- TX power-control state: `nphy_txpwrctrl`, `nphy_txpwr_idx[]`, `nphy_txpwrindex[]` subfields, `tx_srom_max_rate_2g[]`, `tx_srom_max_rate_5g_mid[]`, `tx_srom_max_rate_5g_low[]`, `tx_srom_max_rate_5g_hi[]`.
- Carrier-search nesting state: `nphy_deaf_count`, `classifier_state`, and `clip_state`.

It also writes a large number of PHY registers, radio registers, and PHY tables. Important tables include `NPHY_TBL_ID_SAMPLEPLAY`, `NPHY_TBL_ID_IQLOCAL`, `NPHY_TBL_ID_RFSEQ`, `NPHY_TBL_ID_AFECTRL`, `NPHY_TBL_ID_CORE1TXPWRCTL`, `NPHY_TBL_ID_CORE2TXPWRCTL`, `NPHY_TBL_ID_SCALARTBL0/1`, and `NPHY_TBL_ID_EPSILONTBL0/1`.

MAC/PHY access state is also affected: calibration paths suspend and enable the MAC, enter/exit PHY register access, set shared-memory CTS duration, apply `MCTL_PHYLOCK` for target power recalculation on D11 corerev 11/12, and use `wlapi_bmac_mhf()`/`wlapi_bmac_phyclk_fgc()` on older revisions.

## Dependencies

This chunk depends on earlier definitions and helpers in the same driver:

- Register/table access helpers: `read_phy_reg`, `write_phy_reg`, `mod_phy_reg`, `or_phy_reg`, `and_phy_reg`, `read_radio_reg`, `write_radio_reg`, `mod_radio_reg`, `or_radio_reg`, `and_radio_reg`, `READ_RADIO_REG2/3`, `WRITE_RADIO_REG2/3`, `wlc_phy_table_read_nphy()`, and `wlc_phy_table_write_nphy()`.
- Revision/channel helpers and constants: `NREV_*`, `D11REV_IS`, `CHSPEC_IS2G/5G/40`, `PHY_IPA`, `PHY_MUTED`, `PHY_CORE_*`, `RADIO_2055/2056/2057` register IDs, RF control override IDs, TXP rate constants, `WL_CHAN_FREQ_RANGE_*`, `PHY_TPC_*`, and calibration state enums.
- Calibration helpers outside this line range: `wlc_phy_rssi_cal_nphy_rev3()`, the setup portion of `wlc_phy_rssi_cal_nphy_rev2()`, `wlc_phy_poll_rssi_nphy()`, `wlc_phy_set_rssi_2055_vcm()`, `wlc_phy_scale_offset_rssi_nphy()`, `wlc_phy_rssisel_nphy()`, `wlc_phy_resetcca_nphy()`, `wlc_phy_clip_det_nphy()`, `wlc_phy_classifier_nphy()`, `wlc_phy_rfctrl_override_nphy()`, `wlc_phy_rfctrl_override_nphy_rev7()`, `wlc_phy_rfctrl_override_1tomany_nphy()`, `wlc_phy_rfctrlintc_override_nphy()`, `wlc_phy_force_rfseq_nphy()`, `wlc_phy_read_lpf_bw_ctl_nphy()`, `wlc_phy_precal_txgain_nphy()`, `wlc_phy_savecal_nphy()`, `wlc_phy_restore_tx_digi_filts_nphy()`, `wlc_phy_ipa_set_tx_digi_filts_nphy()`, `wlc_phy_ipa_restore_tx_digi_filts_nphy()`, `wlc_phy_txpwrctrl_coeff_setup_nphy()`, `wlc_phy_txpwrctrl_idle_tssi_nphy()`, `wlc_phy_txpwrctrl_pwr_setup_nphy()`, `wlc_phy_txpwr_limit_to_tbl_nphy()`, `wlc_phy_radio205x_vcocal_nphy()`, `wlc_phy_cal_perical_mphase_restart/reset()`, `wlc_phy_rxcore_getstate_nphy()`, `wlc_phy_rxcore_setstate_nphy()`, `wlc_phy_get_chan_freq_range_nphy()`, `wlc_phy_get_ipa_gaintbl_nphy()`, `wlc_phy_papd_decode_epsilon()`, `wlc_phy_nbits()`, and `wlc_phy_tx_iq_war_nphy()`.
- Static data tables defined elsewhere in or near this file: N-PHY TPC gain tables, IPA gain tables, PAPD scalar and gain-delta tables, PAD/PGA gain code lists, IQ calibration parameter tables, and RX calibration gain tables.
- Kernel/system services: `kmalloc`, `kmalloc_array`, `kmalloc_objs`, `kfree`, `GFP_ATOMIC`, `WARN`, `WARN_ON`, `SPINWAIT`, `udelay`, `mdelay`, `DIV_ROUND_CLOSEST`, `int_sqrt`, `abs`, `min`, `max`, `ARRAY_SIZE`, BCMA register access, and wlapi MAC/PHY shim calls.

## Risks and Edge Cases

Several helpers assume two N-PHY cores in loops using `core <= 1` or fixed two-element arrays, even where other code uses `pi->pubpi.phy_corenum`. That matches N-PHY hardware but is a migration risk if shared helpers are generalized.

Many calibration flows save state manually and have early returns or error returns that can bypass later cleanup. One notable example is `wlc_phy_cal_txiqlo_nphy()`: if the TX IQ calibration command times out and `WARN(... "HW error: txiq calib")` triggers, it returns `-EIO` inside the command loop before the later playback stop, PHY cleanup, RFSEQ restore, radio cleanup, `phyhang_avoid` restore, and carrier-search release. Any caller or refactor must account for this existing leak path.

`wlc_phy_stay_in_carriersearch_nphy(false)` blindly decrements `pi->nphy_deaf_count`; mismatched enable/disable calls can underflow the counter and prevent classifier/clip restoration. Because many nested helpers call it conditionally through `pi->phyhang_avoid`, changes to `phyhang_avoid` sequencing can break the nesting contract.

The sample-generation path uses `GFP_ATOMIC` allocations and silently returns zero or no-ops on allocation failure. Callers mostly convert zero samples to `-EBADE`, but `wlc_phy_loadsampletable_nphy()` can fail without propagating status to `wlc_phy_gen_load_samples_nphy()`, so a caller may proceed with playback registers even if table loading failed.

Packed bitfield extraction is revision-sensitive and mostly uses literal masks/shifts. Some expressions use broad masks such as `((1 << (32 - 16 + 1)) - 1)` assigned into `u16` destinations, relying on truncation and the packed table format. These are fragile under type-width or static-analysis cleanup.

Power-offset calculations subtract `2 * offset` from `u8` SROM max-power entries without explicit underflow checks. The original SROM data is expected to be sane, but malformed SROM fields could wrap values.

RX IQ compensation math can take `int_sqrt()` of `b` after subtracting `a * a`. There is no explicit negative check before casting to unsigned long, so unusual IQ estimates may produce nonsensical compensation instead of a clean error.

Several functions write both core registers using expressions like `(0 == PHY_CORE_0) ? 0x297 : 0x29b` and `(1 == PHY_CORE_0) ? 0x297 : 0x29b`. These are compile-time core-address selectors but read like runtime conditions and are easy to mis-edit.

`wlc_phy_rxcal_radio_setup_nphy()` appears to use `tx_rx_cal_radio_saveregs[2]` when computing `offtune_val` in pre-radiorev-5 branches, but `[2]` is only saved in the `radiorev >= 5` block immediately above. This may be unreachable for affected radio revisions or an inherited bug; it needs cross-checking against surrounding hardware support assumptions.

`wlc_phy_txpwrctrl_enable_nphy()` updates `pi->nphy_txpwrctrl` only for `PHY_TPC_HW_OFF` and `PHY_TPC_HW_ON`, but the subsequent control flow treats any non-off `ctrl_type` as an enable path. Unknown control values therefore do not update the state field but still program tables/registers with `ishw = 0`, which is a behavioral trap if new TPC modes are added.

## Unresolved Cross-Chunk References

The beginning of the line range is inside `wlc_phy_rssi_cal_nphy_rev2()`, so the source of `target_code`, saved RSSI/radio state arrays, classifier state, clip state, PD masks, and initial RSSI selector setup must be resolved from the previous chunk.

`wlc_phy_rssi_cal_nphy_rev3()` is only called here; its implementation and how its saved state differs from the rev2 tail are outside this chunk.

`wlc_phy_get_ipa_gaintbl_nphy()`, all static gain/code/PAPD tables, and SROM population fields are referenced but not defined in this range. Correct TX gain, PAPD offset, and SROM max-power behavior depends on those tables and on attach-time SROM parsing.

The multiphase calibration state machine depends on constants and reset/restart helpers not visible here, including `MPHASE_CAL_STATE_*`, `wlc_phy_cal_perical_mphase_restart()`, and `wlc_phy_cal_perical_mphase_reset()`.

MAC/PHY locking assumptions depend on callers and surrounding driver state. This chunk suspends/enables MAC and enters/exits PHY register access in `wlc_phy_cal_perical_nphy_run()`, while many lower helpers assume their caller already serialized hardware access.

The report ends exactly at `wlc_phy_stay_in_carriersearch_nphy()`. Any subsequent callers, exported symbol use, and integration with the rest of the N-PHY driver are outside this chunk.

