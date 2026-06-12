# Research: sources/linux/sound/hda/codecs/side-codecs/tas2781_hda.c

## Purpose

`tas2781_hda.c` provides shared HDA helper code for Texas Instruments TAS2781-family side-codec drivers. It handles EFI factory calibration retrieval/conversion, shared removal, and common ALSA control callbacks for profile, DSP program, and DSP configuration selection.

## Important APIs and Data Structures

- `tasdev_fct_efi_guid[]` lists EFI variable GUIDs for Dell, HP, and Lenovo/other calibration stores and is exported.
- `cali_cnv()` converts one calibration register block to big-endian DSP coefficient order while swapping `r0_low_reg` and `invr0_reg`.
- `tas2781_apply_calib()` validates V1/V2/V3 calibration blobs, parses optional calibration register address nodes, converts per-device data, and fills `cali_data`.
- `tas2781_save_calibration()` reads EFI variables named `CALI_DATA` or `SmartAmpCalibrationData`, picks a vendor GUID from `catlog_id`, allocates calibration storage, and applies conversion.
- `tas2781_hda_remove()` removes the component, disables runtime PM, and calls `tasdevice_remove()`.
- Control callbacks include `tasdevice_info_profile()`, `tasdevice_info_programs()`, `tasdevice_info_config()`, getters, and setters for profile/program/config IDs.

## Control Flow

Calibration save first verifies EFI runtime variable support, selects the vendor GUID, probes each known EFI variable name to discover the real size, reads the variable, and calls `tas2781_apply_calib()`. The conversion path distinguishes newer blobs by chip ID `2781`. Newer blobs validate CRC32 over the variable-format node list, optionally update calibration register addresses from a special node, and pack each device's converted data with a leading device index. Older V1 blobs validate a fixed CRC and convert up to the probed device count in reverse order.

Control setters clamp user-provided ALSA integer values into valid ranges, serialize through `codec_lock`, update the current profile/program/config field, and return whether the value changed. Removal unregisters the component before disabling PM and removing TAS device state.

## Dependencies

The file depends on Linux component framework, CRC8/CRC32, EFI runtime services, firmware APIs, I2C headers, runtime PM, ASoC TAS2781 shared structures, and `tas2781_hda.h`. It relies heavily on `struct tasdevice_priv`, `struct calidata`, firmware metadata, and TAS device removal helpers defined outside this subset.

## Integration Points

I2C and SPI TAS2781 HDA bus drivers call `tas2781_save_calibration()` after DSP firmware parsing and loading, use the exported GUID table for chip-specific calibration paths, reuse profile/program/config control callbacks, and call `tas2781_hda_remove()` from bus remove and probe unwind paths. The converted calibration data is consumed by TAS DSP firmware algorithms through the shared TAS device library.

## Risks

EFI variable layout handling is sensitive to blob version, CRC length, device count, and byte order. Bad calibration clears `total_sz` and allows firmware to continue with defaults, which is intentional but can hide factory-data issues without log inspection. The code assumes the TAS shared library structures match the packed calibration formats. Control setters clamp invalid user values rather than returning an error, which may surprise tooling expecting strict validation.

## Test and Build Signals

Build signals include EFI, CRC, component, runtime PM, ASoC TAS2781, and namespace exports resolving. Runtime signals include successful EFI variable discovery, CRC validation, nonzero calibration total size for calibrated systems, valid profile/program/config ranges in ALSA controls, correct change reporting from setters, and clean component/PM/device teardown.
