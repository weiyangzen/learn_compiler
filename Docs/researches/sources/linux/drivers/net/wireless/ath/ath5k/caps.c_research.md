# Research: sources/linux/drivers/net/wireless/ath/ath5k/caps.c

## Purpose

This file derives hardware capabilities for an ath5k device after EEPROM and silicon revision information are available. It sets supported PHY modes, raw frequency ranges, TX queue count, PHY error counter availability, multi-rate retry support, and limited AR5210 PS-Poll register toggles.

## Important APIs/Data Structures

- `ath5k_hw_set_capabilities()` fills `struct ath5k_capabilities` inside `struct ath5k_hw`.
- `ath5k_hw_enable_pspoll()` and `ath5k_hw_disable_pspoll()` toggle AR5210 STA_ID1 bits for PS-Poll behavior.
- `struct ath5k_capabilities` stores capability bitmaps, frequency ranges, EEPROM state, queue counts, and feature booleans.
- EEPROM header helpers such as `AR5K_EEPROM_HDR_11A()`, `AR5K_EEPROM_HDR_11B()`, and `AR5K_EEPROM_HDR_11G()` gate advertised modes.

## Control Flow

- `ath5k_hw_set_capabilities()` reads `caps->cap_eeprom.ee_header`, then branches on `ah->ah_version`.
- AR5210 is treated as 5 GHz-only AR5110 hardware with the middle 5 GHz range and 11a mode.
- Later hardware derives 5 GHz and 2 GHz ranges from EEPROM mode bits, applies the 4.9 GHz regulatory allowance via `ath_is_49ghz_allowed()`, and sets 11a/11b/11g mode bits when supported.
- If the radio revision indicates a 2112 2 GHz-only radio, 11a support is cleared.
- Queue count is set to two queues for AR5210 and full QCU queue count for later hardware.
- PHY error counters are marked present from AR5213A onward, and MRR support is enabled only for AR5212 generation hardware.
- PS-Poll helpers return success only on AR5210 and otherwise return `-EIO`.

## Dependencies

- `ath5k.h` supplies `struct ath5k_hw`, capability structures, mode constants, and public prototypes.
- `reg.h` supplies STA_ID1 register bits for PS-Poll helpers.
- `debug.h` is included for normal ath5k diagnostics, although this file has little logging.
- `../regd.h` provides `ath_is_49ghz_allowed()` for regulatory-dependent 4.9 GHz range selection.

## Integration Points

- `attach.c` calls `ath5k_hw_set_capabilities()` after EEPROM initialization and radio identification.
- `base.c` consumes `cap_mode` and frequency ranges to construct mac80211 bands and channels.
- `base.c` and descriptor setup use `cap_queues.q_tx_num` and `cap_has_mrr_support` to choose queue layout and retry behavior.
- `debug.c` reports `cap_has_phyerr_counters` in the ANI debugfs view.
- ANI and RX descriptor handling use `cap_has_phyerr_counters` to decide whether to report PHY errors through software.

## Risks

- Capability results depend on EEPROM correctness; corrupt or unusual EEPROM headers can hide bands or modes even if the radio could support them.
- The `cap_needs_2GHz_ovr` override is expected to be set by AHB probe code outside this file; missing that integration can mis-advertise SoC 2 GHz modes.
- Frequency ranges are broad hardware ranges and not final regulatory channels, so callers must still apply regulatory filtering.
- PS-Poll helpers are AR5210-only stubs for later hardware; callers must not assume generic power-save support.

## Test/Build Signals

- Build signal: this file should compile with both PCI and AHB configurations because it references shared capability fields.
- Runtime signal: `ath5k_setup_bands()` should expose expected 2 GHz and/or 5 GHz bands after capabilities are set.
- Runtime signal: queue setup in `base.c` should choose four data queues on capable hardware and one data queue on older limited hardware.
- Debug signal: the ANI debugfs file should report whether PHY error counters are available consistently with the MAC revision.
