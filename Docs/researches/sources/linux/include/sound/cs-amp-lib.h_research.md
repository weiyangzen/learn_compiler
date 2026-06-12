# Research: sources/linux/include/sound/cs-amp-lib.h

## Purpose
This header defines common Cirrus smart-amplifier calibration support. It models packed calibration records, EFI calibration blobs, firmware control names, helper APIs for DSP/EFI calibration exchange, vendor speaker ID lookup, debugfs creation, and test hooks.

## Important APIs/Data Structures
`struct cirrus_amp_cal_data` stores two-word calibration target and time, ambient temperature, status, and resistance as a packed hardware/firmware record. `struct cirrus_amp_efi_data` stores a packed variable-size EFI blob with count and calibration entries. `struct cirrus_amp_cal_controls` names DSP algorithm, memory region, and firmware controls for ambient, calR, status, and checksum. APIs read/write calibration coefficients through `struct cs_dsp`, write ambient temperature, get/set EFI calibration data, get vendor speaker ID, obtain vendor-specific variant IDs, and create debugfs. `cs_amp_cal_target_u64()` converts the two target words into a 64-bit UID. `struct cs_amp_test_hooks` exposes EFI and coefficient read/write hook points for tests.

## Control Flow
Smart-amp drivers obtain calibration data from EFI or firmware controls, translate target IDs with `cs_amp_cal_target_u64()`, then write or read coefficients through CS DSP controls described by `cirrus_amp_cal_controls`. Factory or debug paths can update EFI calibration data and debugfs entries. Test builds can replace EFI/DSP operations through the exported hook table.

## Dependencies
The header includes EFI and Linux integer types, forward-declares `struct cs_dsp`, and references `struct device` and `struct dentry`. It is designed to be shared by Cirrus amplifier drivers such as CS35L56.

## Integration Points
It integrates Cirrus DSP firmware, platform EFI variables, vendor speaker identification, and debugfs calibration workflows. `sound/cs35l56.h` includes this header and stores `cirrus_amp_cal_data` plus calibration-control pointers in its base state.

## Risks
Packed EFI structures are ABI-sensitive and must match firmware layout exactly. Calibration target matching by UID and amplifier index can misapply coefficients if IDs or counts are wrong. Test hooks are global pointers, so test setup must avoid leaking hook state between cases.

## Test/Build Signals
Build signals include drivers using CS DSP firmware and EFI support. Runtime signals include successful EFI variable reads/writes, calibration coefficients accepted by firmware, debugfs calibration data round-tripping, correct vendor speaker ID selection, and test hook coverage for error paths.

