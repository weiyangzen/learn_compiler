# Research: sources/linux/drivers/net/wireless/broadcom/b43/phy_n.c

## Purpose

`phy_n.c` implements the Broadcom b43 driver's IEEE 802.11n N-PHY support. It is the PHY operations backend for N-PHY devices: it allocates and initializes `struct b43_phy_n`, programs N-PHY and radio registers, switches channels, runs calibration, handles RSSI and TX power control state, applies revision-specific workarounds, and exposes the N-PHY operation table as `b43_phyops_n`.

The file is highly hardware-facing. Most routines translate device revision, radio revision, band, bandwidth, SPROM flags, and cached calibration state into direct `b43_phy_*`, `b43_radio_*`, `b43_ntab_*`, MMIO, SHM, PMU, and chipcommon writes.

## Important APIs and Data Structures

- `const struct b43_phy_operations b43_phyops_n`: exported integration table for N-PHY. It wires allocation, free, structure preparation, init, PHY register mask/set, radio read/write, software RF kill, analog switching, channel switching, default channel, and TX power recalculation into the common b43 core.
- `struct nphy_txgains`: per-core TX gain tuple (`tx_lpf`, `txgm`, `pga`, `pad`, `ipa`) used by TX/RX IQ calibration and gain extraction.
- `struct nphy_iqcal_params`: per-core IQ calibration gain parameters and noise-correlation values derived from target TX gains.
- `struct nphy_iq_est`: accumulator results from the PHY IQ estimator (`i*_pwr`, `q*_pwr`, `iq*_prod`) used to compute RX IQ compensation.
- RF control enums:
  - `enum b43_nphy_rf_sequence` selects RX/TX/reset/gain RF sequencer commands.
  - `enum n_rf_ctl_over_cmd` groups one-to-many RF control overrides for rev7+.
  - `enum n_intc_override` controls internal RF override paths such as TR switch, PA, and external LNA state.
  - `enum n_rssi_type` and `enum n_rail_type` classify RSSI calibration targets and I/Q rails.
- `struct b43_phy_n` is the main persistent state, accessed through `dev->phy.n`. This file initializes and updates fields such as `hang_avoid`, `spur_avoid`, `gain_boost`, `txrx_chain`, `phyrxchain`, `txpwrctrl`, `ipa2g_on`, `ipa5g_on`, RSSI calibration caches, IQ calibration caches, TX power tables, playback overrides, and multi-phase calibration fields.

## Control Flow

Initialization starts through `b43_nphy_op_allocate`, `b43_nphy_op_prepare_structs`, and `b43_nphy_op_init`. `b43_nphy_op_prepare_structs` zeros `struct b43_phy_n`, chooses conservative default runtime flags, enables hardware TX power control for newer PHYs or selected boards, and derives internal-PA flags from SPROM FEM data. `b43_nphy_op_init` calls `b43_phy_initn`, the main N-PHY initialization sequence.

`b43_phy_initn` performs the broad bring-up pipeline:

1. Applies selected board/chip control workarounds and derives `use_int_tx_iq_lo_cal`.
2. Initializes N-PHY tables with `b43_nphy_tables_init`.
3. Clears RF and AFE overrides, resets RF control registers, sets base N-PHY timing and MIMO settings, and updates TX/RX chain masks.
4. Programs internal or external PA digital filters.
5. Applies revision-specific workarounds through `b43_nphy_workarounds`.
6. Resets CCA, clocks the PHY, and forces RF sequences for older PHY revisions.
7. Disables TX power control, fixes static TX power, measures idle TSSI, prepares TX power control tables, and uploads TX gain tables.
8. Performs or restores RSSI calibration, then performs or restores IQ calibration depending on cached band/channel state and measurement hold/mute flags.
9. Sets TX power coefficients, restores the requested TX power-control state, writes final MAC timing registers, applies TX LPF bandwidth, and runs spur workarounds.

Channel switching enters through `b43_nphy_op_switch_channel`, which validates the requested channel number against the current band and delegates to `b43_nphy_set_channel`. `b43_nphy_set_channel` looks up the matching channel-table entry for radio 2055, 2056, or 2057 based on PHY revision; rev19+ currently returns `-ESRCH`. It adjusts HT40 sideband bits, programs radio-specific channel data (`b43_radio_2055_setup`, `b43_radio_2056_setup`, or `b43_radio_2057_setup`), then calls `b43_nphy_channel_setup` for common PHY bandwidth, BPHY reset, channel-14 classifier, TX power fix, LNA adjustment, spur avoidance, and CCA reset.

RF sequencing and override helpers are shared across init, calibration, and workarounds. `b43_nphy_force_rf_sequence` triggers hardware sequencer commands and polls for completion. `b43_nphy_rf_ctl_override`, `b43_nphy_rf_ctl_override_rev7`, `b43_nphy_rf_ctl_override_one_to_many`, and `b43_nphy_rf_ctl_intc_override` program override masks differently for pre-rev3, rev3+, rev7+, and partially stubbed rev19+ hardware.

RSSI calibration flows through `b43_nphy_rssi_cal`. Pre-rev3 devices run `b43_nphy_rev2_rssi_cal` for NB/W1/W2 RSSI types; rev3+ devices run `b43_nphy_rev3_rssi_cal`; rev19+ is still TODO. Calibration saves classifier, clip, RF, PHY, and radio state, selects RSSI paths, polls samples using `b43_nphy_poll_rssi`, computes offsets, writes RSSI scale/offset registers, stores band-specific caches, and restores hardware state. `b43_nphy_restore_rssi_cal` replays cached radio and PHY RSSI settings for the active band.

TX power control uses a second pipeline. `b43_nphy_op_recalc_txpower` builds a PPR from SPROM limits, regulatory/user limits, and a hard minimum, then suspends the MAC while `b43_nphy_tx_power_ctl_setup` and `b43_nphy_tx_power_ctrl` program hardware tables and command bits. `b43_nphy_tx_power_fix` writes static gain state when power control is off. `b43_nphy_tx_power_ctl_idle_tssi` temporarily transmits a tone and polls TSSI to seed idle TSSI values. `b43_nphy_tx_prepare_adjusted_power_table` expands per-rate offsets into the 84-entry hardware adjusted-power table.

IQ and LO calibration use sample generation and playback helpers. `b43_nphy_gen_load_samples` builds CORDIC IQ samples and uploads them through `b43_nphy_load_samples`; `b43_nphy_run_samples` controls sample playback and optional LPF/baseband multiplier overrides; `b43_nphy_stop_playback` restores playback-related state. `b43_nphy_cal_tx_iq_lo` sets target gains, prepares radio/PHY calibration state, runs tone/sample playback, executes table-driven calibration commands, saves best coefficients, cleans up, and restores previous gains. RX IQ calibration is implemented for rev2-era hardware in `b43_nphy_rev2_cal_rx_iq`; `b43_nphy_rev3_cal_rx_iq` currently returns `-1`.

## Dependencies

- Linux kernel APIs: `linux/cordic.h`, `linux/delay.h`, `linux/slab.h`, `linux/types.h`, allocation helpers, `udelay`, `msleep`, `usleep_range`, `clamp_val`, `min_t`, `int_sqrt`, `hweight32`, and cfg80211 channel/band types.
- b43 core headers and helpers: `b43.h`, `main.h`, `ppr.h`, register accessors, MAC suspend/enable, channel switching, debug/error logging, host flags, SHM writes, MMIO reads/writes, and TX power PPR helpers.
- N-PHY definitions and tables: `phy_n.h`, `tables_nphy.h`, and functions/tables such as `b43_nphy_tables_init`, channel table lookups, RF-control override tables, gain workaround entries, TX gain tables, TX filter coefficients, IQ calibration ladders, and LO scale tables.
- Radio-specific definitions and init tables: `radio_2055.h`, `radio_2056.h`, `radio_2057.h`, plus `b2055_upload_inittab`, `b2056_upload_inittabs`, `b2056_upload_syn_pll_cp2`, `r2057_upload_inittabs`, and `r2057_get_chantabent_rev7`.
- Bus-specific chipcommon/PMU access guarded by `CONFIG_B43_BCMA` and `CONFIG_B43_SSB`, including `bcma_cc_set32`, `bcma_chipco_gpio_control`, `bcma_pmu_spuravoid_pllupdate`, `chipco_set32`, `ssb_chipco_gpio_control`, and `ssb_pmu_spuravoid_pllupdate`.
- SPROM and board metadata: board flags, FEM data, PA coefficients, per-band max power, TX power indexes, antenna/power-gain flags, chip IDs, package IDs, board vendor/type/revision, and bus type all steer calibration and workarounds.

## Integration Points

- Common PHY dispatch: `b43_phyops_n` is consumed by the b43 core to operate N-PHY devices.
- Radio register routing: `b43_nphy_op_radio_read` and `b43_nphy_op_radio_write` adapt common radio access to N-PHY radio routing; rev7+ reads add the 0x2057 route bit.
- MAC coordination: many flows require `b43_mac_suspend`/`b43_mac_enable` or MAC/PHY clock and lock manipulation to safely alter registers, especially classifier changes, RX core state, and TX power recalculation.
- Channel management: `b43_nphy_op_switch_channel` integrates cfg80211 channel state with b43 channel tables and the common `b43_switch_channel` path used during RF kill unblocking and radio post-init.
- Calibration caches: RSSI and IQ calibration state are stored in `dev->phy.n` by band and channel type, then restored on later init/channel operations when valid.
- Power policy: TX power recalculation integrates SPROM capabilities, regulatory channel max power, user desired power, PPR helpers, and hardware TX power-control tables.
- Firmware/shared-memory interaction: `b43_nphy_tx_iq_workaround` and `b43_nphy_tx_pwr_ctrl_coef_setup` write shared memory values used by the microcode for N-PHY TX IQ and power-control state.
- PMU/chipcommon: spur avoidance and external-LNA board setup cross from PHY code into bus chipcommon/PMU logic.

## Risks

- Rev19+ support is broadly incomplete. Many key paths contain TODOs or return early: RF overrides, RSSI selection/calibration, gain workarounds, TX power setup/control, TX calibration radio setup, channel switching, RF kill, and analog switching.
- Rev7+ support has partial TODOs in gain workarounds, LPF/sample override handling, power-control enable details, and some radio-revision-specific paths. Several comments explicitly question rev7/rev19 behavior.
- RX IQ calibration for rev3+ returns `-1`, so full init can skip saving calibration even after successful TX IQ/LO calibration on those PHYs.
- The file is dominated by direct magic-number hardware programming. Register masks and table offsets vary by PHY revision, radio revision, band, channel width, and board flags, making regressions hard to detect without matching hardware.
- Several calibration flows temporarily override RF, AFE, classifier, clip, PAPD, LPF, RF sequence, and playback state. Missing cleanup on timeout or early return can leave hardware deaf, transmitting, or miscalibrated; one notable example is `b43_radio_2057_rcal`, which returns on timeout before restoring saved PHY/RF state.
- `b43_nphy_stay_in_carrier_search` increments/decrements `deaf_count` without visible underflow protection, so unbalanced calls would corrupt classifier and clip restoration.
- `b43_nphy_load_samples` computes `data[i] = (samples[i].i & 0x3FF << 10);`; because shift has higher precedence than bitwise AND, this masks with `0xFFC00` rather than masking to 10 bits before shifting. If unintended, sample table packing can be wrong.
- Several comments document intentional divergence from specs to match Broadcom `wl`, and multiple `FIXME`/disabled blocks show unresolved behavior. This raises compatibility risk when changing seemingly isolated routines.
- Channel switching for unsupported/missing table entries returns `-ESRCH`; rev19+ always does so in current code.
- Hardware waits have bounded polling and log timeouts, but many callers continue after timeout, so runtime behavior depends on hardware tolerance.

## Test and Build Signals

- Compile-time signals should come from a kernel build that includes b43 N-PHY support across both BCMA and SSB configurations when possible, because this file has bus-conditional code paths.
- Useful static checks include sparse/smatch-style analysis for bitmask precedence, signed/unsigned truncation in gain and calibration math, array bounds, unchecked early returns after saved-state mutations, and `__maybe_unused`/dead-code warnings around TODO-stubbed paths.
- Runtime validation needs real matching Broadcom N-PHY hardware across PHY revisions and radio revisions. Important smoke tests are module load, radio on/off through software RF kill, init after cold boot and resume, 2.4 GHz and 5 GHz association, HT20/HT40 channel changes, channel 14 behavior where available, TX under regulatory power limits, and repeated channel switches without calibration state drift.
- Calibration-specific signals are kernel log absence of messages such as `RF sequence status timeout`, `intc override timeout`, `Radio 0x2057 rcal timeout`, `Radio recalibration timeout`, `radio post init timeout`, `run samples timeout`, and allocation failures during sample generation/loading.
- Functional RF signals include stable RSSI readings, successful TX power recalculation after desired-power or regulatory changes, no stuck deaf/carrier-search state, no persistent sample playback, and comparable throughput/error rates before and after init or channel changes.
- Hardware coverage should include at least pre-rev3/radio2055, rev3-6/radio2056, and rev7+/radio2057 devices; rev19+ should be treated as unsupported or incomplete until the TODO paths are implemented.
