# Research: sources/linux/drivers/net/wireless/ath/ath9k/ar9002_phy.c

## Purpose

This file supplies AR9002 PHY and radio operations for ath9k. It programs channel frequency synthesis, spur mitigation, open-loop power-control initialization, PLL calculation, noise-floor reads and limits, antenna-diversity configuration, spectral scan control, TX99 test mode, and the PHY operation attachment point.

## Important APIs/Data Structures

- `ar9002_hw_attach_phy_ops()` is the public entry point. It installs private PHY callbacks and public hardware ops, then initializes noise-floor limits.
- `ar9002_hw_set_channel()` programs `AR_PHY_SYNTH_CONTROL` for 2 GHz fractional mode and 5 GHz integer or fractional modes.
- `ar9002_hw_spur_mitigate()` searches EEPROM spur entries and programs spur filter, pilot mask, channel mask, and timing registers when a spur falls near the current channel.
- `ar9002_olc_init()` initializes open-loop power-control state for AR9280/AR9287-era chips.
- `ar9002_hw_compute_pll_control()` returns the RTC PLL control word for normal, 5 GHz, half-rate, and quarter-rate channels.
- `ar9002_hw_do_getnf()` reads primary and extension-chain noise-floor values into `NUM_NF_READINGS`.
- `ar9002_hw_antdiv_comb_conf_get()` and `ar9002_hw_antdiv_comb_conf_set()` marshal `struct ath_hw_antcomb_conf` to and from `AR_PHY_MULTICHAIN_GAIN_CTL`.
- Spectral scan is handled by `ar9002_hw_spectral_scan_config()`, `ar9002_hw_spectral_scan_trigger()`, and `ar9002_hw_spectral_scan_wait()`.

## Control Flow

- Channel setup starts by computing channel centers and preserving the high bits of `AR_PHY_SYNTH_CONTROL`. For 2 GHz channels it selects fractional mode, computes `CHANSEL_2G(freq)`, and applies channel-14 CCK handling either through AR9287 ini tables or by toggling `AR_PHY_CCK_TX_CTRL_JAPAN`.
- For 5 GHz channels, `ar9002_hw_set_channel()` consults `EEP_FRAC_N_5G` and channel spacing. It either uses fractional 5 GHz mode with `CHANSEL_5G(freq)` and `AR_AN_SYNTH9_REFDIVA`, or computes integer `ndiv` fields before writing the synthesizer register and updating `ah->curchan`.
- Spur mitigation walks `AR_EEPROM_MODAL_SPURS`, converts EEPROM spur encodings to baseband offset, filters by HT20/HT40 bounds, enables spur RSSI/filter/channel/pilot masks when needed, computes delta phase and spur frequency fields, delegates common mask programming to `ar5008_hw_cmn_spur_mitigate()`, and flushes buffered register writes.
- Open-loop control either enables AR9287 temperature-sense TX power mode or snapshots the AR9280 TX gain table into `ah->originalGain` and resets `ah->PDADCdelta`.
- Noise-floor handling reads signed CCA fields for chain 0 and optionally chain 1, including extension-channel readings only for HT40, then `ar9002_hw_set_nf_limits()` selects nominal/min/max values by silicon revision.
- Spectral scan config disables the feature when `param->enabled` is false; otherwise it enables FFT reporting, handles chip-specific short-repeat/count fields, clamps non-endless count values, and programs period and FFT period before trigger/wait operations use the active bit.
- TX99 start writes a fixed collection of diagnostic, timing, retry, queue, and receive-disable registers; stop re-disables RX through `AR_DIAG_RX_DIS`.

## Dependencies

- Includes `hw.h` for ath9k core structures, EEPROM ops, channel helpers, revision predicates, register IO macros, and operation-table accessors.
- Includes `ar9002_phy.h` for AR9002 PHY register addresses, masks, shifts, and noise-floor constants.
- Depends on external helpers such as `ath9k_hw_get_channel_centers()`, `ath9k_hw_analog_shift_rmw()`, `REG_WRITE_ARRAY()`, `ar5008_hw_cmn_spur_mitigate()`, `ath9k_hw_wait()`, and `ath9k_hw_common()`.
- Optional Bluetooth coexistence support is compiled under `CONFIG_ATH9K_BTCOEX_SUPPORT` and depends on BT coexistence registers and `struct ath_btcoex_hw`.

## Integration Points

- `ar9002_hw_attach_phy_ops()` wires AR9002 behavior into `struct ath_hw_private_ops` fields including `rf_set_freq`, `spur_mitigate_freq`, `olc_init`, `compute_pll_control`, and `do_getnf`.
- The same attach function wires public `struct ath_hw_ops` callbacks for antenna combining, spectral scan, TX99, and optionally Bluetooth antenna diversity.
- Channel setup integrates with ini data through `ah->iniCckfirJapan2484` and `ah->iniCckfirNormal`, which are populated from AR9287 init-value tables.
- EEPROM integration supplies fractional-N policy and modal spur frequencies through `ah->eep_ops`.
- ANI/calibration code consumes the noise-floor readings and limits initialized here.

## Risks

- Frequency synthesis is hardware-sensitive. Incorrect `bMode`, `fracMode`, `aModeRefSel`, `refDivA`, or `channelSel` calculations can tune the radio to the wrong frequency or fail channel changes.
- Channel 14 handling is split between AR9287 table writes and older `AR_PHY_CCK_TX_CTRL_JAPAN` toggling. Applying the wrong path can break 2484 MHz CCK behavior.
- Spur mitigation uses fixed-point arithmetic and HT20/HT40-specific bounds. Rounding or sign mistakes can place pilot/channel masks on the wrong bins.
- Spectral scan count has chip-specific endless-mode semantics. A high bit unintentionally set on AR9280 can create endless samples; this file explicitly clamps that case.
- BT antenna diversity rewrites both coexistence mode and PHY switch/antenna fields. Incorrect toggling can interfere with concurrent WLAN/BT receive behavior.

## Test/Build Signals

- Build signal: `CONFIG_ATH9K_BTCOEX_SUPPORT` should compile both with and without the optional BT path.
- Channel signal: successful tuning and association across 2 GHz, 5 GHz, HT20, HT40, half-rate, quarter-rate, and channel 14 validate synthesizer and CCK special-case paths.
- Calibration signal: noise-floor arrays should contain sane signed values for enabled chains and extension channels only when HT40 is active.
- Spectral signal: configured scans should produce finite sample counts unless endless mode was requested, and `spectral_scan_wait` should not time out under normal operation.
- TX99 signal: test mode should start continuous transmit behavior on the selected queue and stop by returning RX to the disabled diagnostic state expected by the test path.
