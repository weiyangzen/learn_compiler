# Research: sources/linux/drivers/net/wireless/ath/ath9k/common-spectral.c

## Purpose
`common-spectral.c` implements common spectral scan support: parsing PHY-error FFT reports, repairing known MAC length anomalies, validating sample metadata, emitting relayfs TLV samples, configuring hardware spectral scans, and exposing debugfs controls.

## Important APIs/Data Structures
- Exported APIs are `ath_cmn_process_fft()`, `ath9k_cmn_spectral_scan_trigger()`, `ath9k_cmn_spectral_scan_config()`, `ath9k_cmn_spectral_init_debug()`, and `ath9k_cmn_spectral_deinit_debug()`.
- Uses `struct ath_spec_scan_priv` for hardware pointer, relay channel, selected spectral mode, and `struct ath_spec_scan` config.
- Processes `struct ath_ht20_mag_info`, `struct ath_ht20_40_mag_info`, `struct ath_radar_info`, and relay output structures from `spectral_common.h`.
- File operations expose `spectral_scan_ctl`, `spectral_short_repeat`, `spectral_count`, `spectral_period`, and `spectral_fft_period`.

## Control Flow
- `ath_cmn_process_fft()` first filters PHY errors to radar/false-radar/spectral types, checks spectral bit, verifies relay buffer space, selects HT20 or HT20/40 parser, scans sample boundaries, repairs single malformed reports when possible, validates max index/magnitude, sends TLVs, updates spectral RX stats, and adds FFT bins to device randomness.
- HT20 and HT20/40 handlers compute RSSI/noise, max magnitudes, bitmap weights, max exponent, TSF, interpolate invalid DC bin, and reject inconsistent reports.
- Scan config maps disabled/background/chanscan/manual modes into hardware spectral config and calls hardware ops under power-save wake/restore.
- Trigger enables PHY radar/error RX filters, re-applies config, and invokes hardware trigger unless TX99 disables it.
- Debug init opens a relay channel and creates control/config files; deinit closes relay resources.

## Dependencies
- Depends on `ath9k.h`, Linux relayfs, random APIs, spectral common TLV structures, hardware spectral ops, RX status fields, config/channel type, and debug RX stat macros.
- Shares radar packet tail format with DFS.

## Integration Points
- `channel.c` triggers spectral scans during channel scan mode after channel reset.
- RX paths call `ath_cmn_process_fft()` for PHY-error frames.
- Debugfs consumers read relay output and configure scan parameters.
- Calibration/noise data is used to report HT40 extension-channel noise.

## Risks
- FFT frame parsing is boundary-sensitive and handles hardware anomalies of missing/extra bytes; off-by-one errors can read invalid data or discard valid samples.
- Spectral and DFS share PHY-error filters; enabling spectral scan affects radar-style RX filtering.
- Relay buffer fullness causes samples to be skipped.
- TX99 builds explicitly disable trigger/control behavior.

## Test/Build Signals
- Build depends on `CONFIG_ATH9K_COMMON_SPECTRAL`; otherwise stubs remove support.
- Runtime signals include debugfs spectral controls, relay `spectral_scan` output, RX spectral good/error counters, and absence of truncation/magnitude mismatch debug floods.
