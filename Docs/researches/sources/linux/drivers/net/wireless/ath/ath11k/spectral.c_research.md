# Research: sources/linux/drivers/net/wireless/ath/ath11k/spectral.c

## Purpose

`spectral.c` implements ath11k spectral scan support. It configures firmware spectral scanning through WMI, receives FFT reports through a direct buffer ring, converts firmware TLVs into the common `fft_sample_ath11k` relayfs format, and exposes debugfs controls for mode, count, and bin size.

## Important APIs/Data Structures

- Debugfs files: `spectral_scan_ctl`, `spectral_count`, and `spectral_bins` read and update `ar->spectral` state.
- Relay channel `spectral_scan` carries parsed FFT samples to userspace using `relay_open()`, `relay_write()`, `relay_reset()`, and `relay_close()`.
- Local firmware TLV structures include `struct spectral_tlv`, `struct spectral_summary_fft_report`, and `struct spectral_search_fft_report`.
- Parsed intermediate structures `ath11k_spectral_summary_report` and `ath11k_spectral_search_report` normalize little-endian firmware fields before sample emission.
- Exported functions are `ath11k_spectral_init()`, `ath11k_spectral_deinit()`, `ath11k_spectral_vif_stop()`, and `ath11k_spectral_reset_buffer()`.
- Internal ring setup uses `ath11k_dbring_srng_setup()`, `ath11k_dbring_set_cfg()`, `ath11k_dbring_buf_setup()`, `ath11k_dbring_wmi_cfg_setup()`, and cleanup counterparts.

## Control Flow

Initialization first checks firmware service support and spectral FFT parameters. For each radio with a direct-buffer capability, it initializes locks/IDR state, allocates the direct buffer ring, sets defaults, marks spectral enabled, and registers debugfs/relayfs files.

Control writes to `spectral_scan_ctl` parse `trigger`, `background`, `manual`, or `disable`. Mode changes call `ath11k_spectral_scan_config()`, which selects a vdev, updates `arvif->spectral_enabled`, clears firmware spectral state, and sends a populated WMI spectral configuration. Trigger writes optionally reconfigure to pick up changed debugfs parameters, then send clear and trigger WMI enable commands.

Data flow enters through the direct-buffer callback `ath11k_spectral_process_data()`. The callback locks `ar->spectral.lock`, validates enablement, parses signed spectral TLVs, records a summary TLV, and processes a scan-search FFT TLV. `ath11k_spectral_process_fft()` validates lengths and magic patterns, extracts metadata, handles 20/40/80/160 MHz width rules, copies frequencies/noise/RSSI, parses in-band bins, computes `max_exp`, and writes the finished sample to relayfs.

Deinitialization disables firmware spectral scan for each enabled radio, clears the enabled flag, unregisters debugfs/relayfs, and frees the ring.

## Dependencies

The file depends on `core.h` and `debug.h` plus Linux relayfs/debugfs/user-copy helpers. It uses `spectral.h` state through `ar->spectral`, WMI spectral command constants and commands, direct buffer ring helpers, hardware spectral parameters in `ab->hw_params.spectral`, the common FFT sample format from spectral common headers, `conf_mutex`, and spinlocks.

## Integration Points

The main integration points are firmware WMI configuration, direct buffer ring delivery, debugfs user control, relayfs sample streaming, and vdev lifetime. `ath11k_spectral_vif_stop()` connects virtual-interface teardown to spectral disablement, and `ath11k_spectral_reset_buffer()` lets higher layers clear relay output without tearing down hardware support.

## Risks

Spectral parsing is sensitive to TLV length, padding, and hardware-specific FFT sizes. The code contains a documented summary length workaround for a hardware TLV bug, so future firmware changes could make validation too strict or too permissive. The 160 MHz fragmentation path depends on alternating `is_primary`, which can mislabel frequencies if reports are dropped or arrive out of expected order. Debugfs writes update settings separately from firmware application, so values take effect on later reconfiguration/trigger rather than always immediately.

## Test/Build Signals

Build signals include compiling with `CONFIG_ATH11K_SPECTRAL` and resolving relayfs, debugfs, WMI, and dbring symbols. Runtime signals include creation of the three debugfs files and `spectral_scan`, successful mode changes, WMI command success, direct-buffer callbacks without parse warnings, and relayfs output containing plausible FFT sample headers, channel widths, frequencies, RSSI, noise, and bin counts.
