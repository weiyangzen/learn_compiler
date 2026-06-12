# Research: sources/linux/drivers/net/wireless/ath/ath10k/spectral.c

## Purpose
Implements ath10k spectral scan support behind `CONFIG_ATH10K_SPECTRAL`. It converts firmware PHY error FFT reports into relayfs spectral samples and exposes debugfs controls for scan mode, count, and bin count.

## Important APIs/Data Structures
Public functions are `ath10k_spectral_process_fft()`, `ath10k_spectral_start()`, `ath10k_spectral_vif_stop()`, `ath10k_spectral_create()`, and `ath10k_spectral_destroy()`. It builds `fft_sample_ath10k` records from `phyerr_fft_report` and `wmi_phyerr_ev_arg`, uses `ath10k_spec_scan` config, and manages relay channel `ar->spectral.rfs_chan_spec_scan`.

## Control Flow
FFT processing validates/fixes bin length, translates channel width, extracts power/peak/RSSI/gain/frequency/noise fields, copies bins, interpolates the DC bin, and writes a TLV sample to relayfs. Debugfs writes call `ath10k_spectral_scan_config()` or trigger, which select a vif, clear previous trigger state, program WMI spectral config, and enable/trigger firmware scanning.

## Dependencies
Depends on relayfs, debugfs, ath10k WMI ops, spectral common TLV definitions, hardware params for bin offset/discard, `conf_mutex`, and vif list state.

## Integration Points
PHY error handling feeds FFT reports here; userspace reads `spectral_scan` relay output and controls scan state through debugfs files. WMI commands program firmware per vdev.

## Risks
Bin-size assumptions and the special 80 MHz/64-bin rejection are hardware-calibration-sensitive. The selected spectral vif must remain valid under `conf_mutex`. Debugfs parameters are only applied when reconfiguring or triggering. Relay channel absence silently drops samples.

## Test/Build Signals
Build with `CONFIG_ATH10K_SPECTRAL` validates the implementation; without it, stubs in `spectral.h` compile. Runtime signals include debugfs files, valid relay TLVs, WMI spectral command success, and `-EINVAL` for unsupported bin sizes or invalid modes.
