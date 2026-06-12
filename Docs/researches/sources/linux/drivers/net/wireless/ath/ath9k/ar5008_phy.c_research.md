# Research: sources/linux/drivers/net/wireless/ath/ath9k/ar5008_phy.c

## Purpose

This file implements PHY-layer support shared by AR5008, AR9001, and AR9002 ath9k hardware. It programs external-radio banks on older parts, tunes channels, applies spur mitigation, initializes baseband state from INI tables, configures ANI and noise-floor handling, sets radar detection defaults, computes PLL values, and maps EEPROM rate power data into the driver transmit-power table.

## Important APIs/Data Structures

- `ar5008_hw_attach_phy_ops()` is the main exported attachment function. It allocates legacy external-radio bank storage, installs many `ath_hw_private_ops` callbacks, chooses the PLL callback, initializes noise-floor limits, radar defaults, and `ah->nf_regs`.
- `ar5008_hw_cmn_spur_mitigate()` is a shared exported helper that writes pilot, channel, and Viterbi masks around a computed spur bin.
- `ar5008_hw_init_rate_txpower()` maps CCK, OFDM, and HT rate power arrays into `ah->tx_power` for 2 GHz and 5 GHz channels.
- External-radio state is represented by static bank tables (`ar5416Bank0`, `ar5416Bank1`, `ar5416Bank2`, `ar5416Bank3`, `ar5416Bank7`) wrapped as `struct ar5416IniArray`, plus mutable `ah->analogBank6Data`.
- Runtime state flows through `struct ath_hw`, `struct ath9k_channel`, `struct chan_centers`, `struct ar5416AniState`, and `struct ath_hw_radar_conf`.

## Control Flow

- Attachment starts in `ar5008_hw_attach_phy_ops()`. For pre-AR9280 devices it allocates `analogBank6Data`, then wires callbacks for RF frequency programming, RF register writes, INI processing, channel register setup, ANI control, noise-floor reads, radar parameters, RF bus ownership, and chainmask restoration.
- Channel tuning enters `ar5008_hw_set_channel()`. It derives the synthesizer center, computes 2 GHz or 5 GHz channel selector fields, handles the 2484 MHz Japan CCK bit, applies the AR5416 force-bias workaround for 2 GHz, writes `AR_PHY(0x37)`, and records `ah->curchan`.
- Full PHY initialization runs through `ar5008_hw_process_ini()`. It selects mode and frequency indexes from band and HT width, writes ADDAC data, mode tables, common tables, optional RX/TX gain tables, RF gain tables, and fast-clock tables, then applies overrides, channel registers, chain masks, open-loop power control, transmit power, and RF register programming.
- Spur mitigation finds EEPROM modal spurs near the current channel in `ar5008_hw_spur_mitigate()`, enables spur filtering registers, computes delta phase and spur frequency, and delegates mask construction to `ar5008_hw_cmn_spur_mitigate()`.
- ANI control uses `ar5008_hw_ani_control_new()` to update OFDM weak signal detection, firstep level, and spur immunity registers while keeping `ah->ani` counters and cached INI defaults coherent.

## Dependencies

- Local headers: `hw.h`, `hw-ops.h`, `../regd.h`, and `ar9002_phy.h`.
- Register access and bitfield macros such as `REG_WRITE`, `REG_READ`, `REG_RMW_FIELD`, `SM`, `MS`, `AR_PHY_*`, `AR_SREV_*`, and channel predicates such as `IS_CHAN_2GHZ()` and `IS_CHAN_HT40()`.
- EEPROM callbacks from `ah->eep_ops`, especially `get_spur_channel`, `get_eeprom`, `get_eeprom_rev`, and optional `set_addac`.
- Shared ath9k helpers including `ath9k_hw_get_channel_centers()`, `ath9k_hw_reverse_bits()`, `ath9k_hw_synth_delay()`, `ath9k_hw_set11nmac2040()`, `ath9k_olc_init()`, `ath9k_hw_apply_txpower()`, and delta-slope helpers.

## Integration Points

- `ar9002_hw_attach_ops()` calls `ar5008_hw_attach_phy_ops()` to make these callbacks active for the AR5008/AR9001/AR9002 family.
- The calibration and reset paths depend on this file's `process_ini`, `init_bb`, `set_rfmode`, `set_delta_slope`, `rfbus_req`, and `rfbus_done` callbacks to establish a valid PHY before calibration work begins.
- EEPROM-provided spur, OB/DB, and power data directly influence RF banks, spur masks, and `ah->tx_power`.
- DFS/radar logic integrates through `priv_ops->set_radar_params`, using defaults from `ar5008_hw_set_radar_conf()`.
- ANI code elsewhere calls the installed `ani_control` and `ani_cache_ini_regs` callbacks to restore or adjust noise-immunity parameters after reset.

## Risks

- Register sequencing is hardware-sensitive. Reordering writes, removing delays around analog shift-register addresses, or changing buffered writes can break older external-radio parts.
- Mode-index and frequency-index selection must stay aligned with the shape of the INI arrays; a wrong index writes valid-looking values for the wrong band or HT width.
- `ar5008_hw_phy_modify_rx_buffer()` performs bit-level swizzling into RF bank data. Off-by-one changes in bit positions or columns can silently corrupt analog programming.
- Spur mitigation uses dense mask arithmetic across fixed-size arrays and register layouts; small bin or index mistakes can degrade receive performance without obvious build failures.
- Several paths are revision-gated by `AR_SREV_*` predicates. A new or misclassified chip revision may take an unsafe legacy path or miss a required workaround.

## Test/Build Signals

- Build signal: this file must compile together with the ath9k register and hardware headers because most behavior is macro-driven and callback signatures are checked at compile time.
- Attachment signal: `ar5008_hw_attach_phy_ops()` returning `0` confirms external bank allocation and callback wiring for the selected revision.
- Reset/channel-change signal: successful execution of `process_ini`, `rf_set_freq`, `set_channel_regs`, and `set_rf_regs` without `-EINVAL` or `-EIO` indicates that channel frequency and INI data are coherent.
- Runtime signal: debug output under `CONFIG`, `ANI`, and error paths reports invalid channels, RF register failures, and ANI parameter transitions.
- Hardware-behavior signal: stable noise-floor readings, radar configuration, expected transmit power per rate, and absence of baseband hangs are the practical validation points for this file.
