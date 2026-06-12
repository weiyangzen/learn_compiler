# Research: sources/linux/sound/soc/codecs/cs-amp-lib.c

## Purpose

`cs-amp-lib.c` provides shared Cirrus Logic smart-amplifier helpers. It writes and reads DSP calibration coefficients, stores and retrieves amplifier calibration entries in vendor or Cirrus EFI variables, fetches vendor-specific speaker IDs and hardware variant IDs, and creates a common Cirrus debugfs directory. The symbols are exported in namespace `SND_SOC_CS_AMP_LIB` for use by codec/amplifier drivers.

## Important APIs and Data Structures

The exported firmware-control APIs are `cs_amp_write_cal_coeffs()`, `cs_amp_read_cal_coeffs()`, and `cs_amp_write_ambient_temp()`. They operate on `struct cs_dsp`, `struct cirrus_amp_cal_controls`, and `struct cirrus_amp_cal_data` from the firmware/ASoC headers. Internal helpers use `cs_dsp_get_ctl()`, `cs_dsp_coeff_write_ctrl()`, and `cs_dsp_coeff_read_ctrl()` under `dsp->pwr_lock`.

EFI calibration support centers on `struct cirrus_amp_efi_data`, which contains a size, count, and flexible array of calibration records. `cs_amp_lib_cal_efivars[]` defines the supported calibration EFI variables, with HP-specific storage searched before Cirrus generic storage. `cs_amp_efi_cal_write_lock` serializes EFI calibration writes.

Other exported APIs are `cs_amp_get_efi_calibration_data()`, `cs_amp_set_efi_calibration_data()`, `cs_amp_get_vendor_spkid()`, `cs_amp_devm_get_vendor_specific_variant_id()`, and `cs_amp_create_debugfs()`. When test hooks are enabled, `cs_amp_test_hooks` exposes internal EFI and coefficient accessors for KUnit static stubbing.

## Control Flow

Writing DSP calibration calls `_cs_amp_write_cal_coeffs()`, verifies firmware controls exist, then writes ambient temperature, calibrated resistance, status, and a checksum value of `calR + 1`. Reading calls `_cs_amp_read_cal_coeffs()`, reads ambient, resistance, and status controls, then fills `calTime[]` with the current real time converted to Windows 100 ns time since 1601.

EFI reads use `cs_amp_get_cal_efi_buffer()`. It searches known calibration variables, obtains the size, validates that the data is large enough for the header and declared count, handles zero-filled preallocated BIOS storage by adopting the variable size, and returns an allocated buffer. `_cs_amp_get_efi_calibration_data()` first searches valid non-empty entries by non-zero target UID, then optionally falls back to an index when the indexed entry is valid and either wildcard-targeted or no target UID was requested.

EFI writes use `_cs_amp_set_efi_calibration_data()`. It rejects calibration data with zero target UID, reads an existing variable when present, preserves the existing variable name, GUID, and attributes, fills count for zero-filled reserved data, finds an existing matching UID or empty slot when no index is forced, deduplicates matching targets when an index is forced, grows the variable as needed, writes the selected entry, and calls EFI set-variable. The public wrapper serializes this flow with `cs_amp_efi_cal_write_lock`.

Vendor speaker ID support probes one-byte EFI variables for Lenovo and HP encodings and maps known byte values to speaker IDs 0 or 1. Vendor variant ID support currently handles Dell SSIDExV2 data: it reads a NUL-terminated EFI string, parses underscore-delimited fields, validates that the second field is exactly two characters, and returns that field as devm-managed memory when the caller is Dell or does not know the vendor.

## Dependencies

The file depends on EFI runtime services, debugfs, PCI vendor IDs, timekeeping, allocation helpers, mutexes, overflow-safe struct sizing, Cirrus DSP firmware support, and `<sound/cs-amp-lib.h>`. DSP coefficient access requires `CONFIG_FW_CS_DSP` to be reachable, while EFI functionality is compiled to return not-found unless EFI or test hooks are enabled. KUnit static stubs are included for test redirection.

## Integration Points

Codec drivers use this library to load calibration from EFI, write calibration into DSP firmware controls, persist newly measured calibration, get vendor speaker IDs for selecting tuning, derive Dell variant IDs for firmware naming, and create debugfs nodes under `cirrus_logic/<dev_name>`. The module imports namespace `FW_CS_DSP` and exports all public helpers under `SND_SOC_CS_AMP_LIB`, so consumers must import that namespace.

## Risks

EFI data validation is critical because firmware variables are external, mutable storage. The code checks short headers, count overflows, excessive counts over 128, and zero target IDs on write, but callers still need correct target UID and amp index policy to avoid selecting fallback entries unexpectedly. EFI write failures are mapped to Linux errors; write-protected or unsupported variables become access errors.

DSP coefficient access depends on firmware control names, algorithm ID, memory region, and the DSP control list being populated. Missing firmware controls return `-ENOENT`, and unavailable `CONFIG_FW_CS_DSP` returns `-ENODEV`. The checksum convention is local to this library and must remain aligned with firmware expectations. Dell SSIDEx parsing is intentionally narrow and can return `-ENOENT` for older or malformed strings.

## Test and Build Signals

Build signals include successful namespace exports, optional `CONFIG_FW_CS_DSP` integration, and optional EFI support. KUnit coverage is provided by `cs-amp-lib-test.c` when `CONFIG_SND_SOC_CS_AMP_LIB_TEST_HOOKS` is enabled. Runtime validation should check coefficient write/read ordering and endian conversion, EFI calibration retrieval by UID and index, creation/growth/replacement/deduplication of EFI entries, preservation of EFI attributes, vendor speaker ID reads for Lenovo/HP values, Dell SSIDExV2 parsing, and debugfs directory creation.
