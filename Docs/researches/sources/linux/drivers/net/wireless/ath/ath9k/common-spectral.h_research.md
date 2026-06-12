# Research: sources/linux/drivers/net/wireless/ath/ath9k/common-spectral.h

## Purpose
`common-spectral.h` defines spectral scan modes, FFT/radar packet layouts, per-device spectral scan private state, sample size constants, inline helpers for packed magnitude metadata, and conditional spectral APIs.

## Important APIs/Data Structures
- `enum spectral_mode` defines disabled, background, manual, and channel-scan operation.
- `struct ath_radar_info`, `struct ath_ht20_mag_info`, `struct ath_ht20_fft_packet`, `struct ath_ht20_40_mag_info`, and `struct ath_ht20_40_fft_packet` document hardware report layouts.
- `struct ath_spec_scan_priv` stores `ath_hw`, relay channel, current mode, and hardware spectral config.
- Inline helpers include `spectral_max_magnitude()`, `spectral_max_index()`, `spectral_max_index_ht40()`, `spectral_max_index_ht20()`, and `spectral_bitmap_weight()`.
- Conditional prototypes expose debug init/deinit, trigger/config, and FFT processing.

## Control Flow
- Inline metadata helpers decode packed fields and normalize signed max-bin indices into array positions.
- Compile-time control depends on `CONFIG_ATH9K_COMMON_SPECTRAL`; disabled builds use no-op or zero-return stubs.

## Dependencies
- Includes `../spectral_common.h` for TLV output formats and bin counts.
- Implemented by `common-spectral.c` when spectral support is enabled.

## Integration Points
- Used by RX PHY-error processing, channel-scan triggering, and debugfs setup.
- `struct ath_spec_scan_priv` is embedded in ath9k softc state and passed through common code.

## Risks
- Packet structs are marked as reference-only because MAC can vary byte counts; callers must not blindly cast full reports.
- Packed max-index sign handling is subtle; incorrect normalization corrupts FFT sample metadata.
- Stubbed builds silently drop spectral functionality.

## Test/Build Signals
- Build matrix should cover spectral enabled and disabled.
- Runtime signals include valid decoded HT20/HT40 samples and spectral debugfs presence.
