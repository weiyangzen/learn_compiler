# Research: sources/linux/sound/soc/intel/common/soc-acpi-intel-ssp-common.c

## Purpose

This file provides common Intel ACPI helper routines for detecting SSP-attached codecs and amplifiers and for turning those detections into names or topology suffixes used by SOF machine selection.

## Important APIs and Data Structures

- `struct codec_map` binds a display name, topology suffix, ACPI HID, and `enum snd_soc_acpi_intel_codec`.
- `codecs[]` lists headset/codecs such as CS42L42, DA7219, ES83xx, NAU8825, RT5650, and RT5682 variants.
- `amps[]` lists amplifier or monolithic parts such as CS35L41, MAX983xx, NAU8318, RT101x, RT1308, TAS2563, and RT5650.
- Exported helpers: `snd_soc_acpi_intel_detect_codec_type()`, `snd_soc_acpi_intel_detect_amp_type()`, `snd_soc_acpi_intel_get_codec_name()`, `snd_soc_acpi_intel_get_codec_tplg_suffix()`, and `snd_soc_acpi_intel_get_amp_tplg_suffix()`.

## Control Flow

Detection helpers linearly scan their corresponding map and call `acpi_dev_present()` for each HID. Getter helpers scan codec first, or amplifier maps as appropriate, and return static strings or `NULL`.

## Dependencies

The file depends on ACPI enumeration, `<sound/soc-acpi.h>`, and `<sound/soc-acpi-intel-ssp-common.h>` definitions for HID constants and codec enum values.

## Integration Points

The exported namespace `SND_SOC_ACPI_INTEL_MATCH` is consumed by Intel SOF ACPI match and machine-driver code when completing topology names and distinguishing codec-vs-amplifier layouts.

## Risks

Map ordering matters, especially because RT5650 is listed as a monolithic fallback in `amps[]`. Incorrect HIDs or suffixes can silently select a wrong topology. Linear first-match behavior cannot represent multiple simultaneous candidates without caller-side policy.

## Test and Build Signals

Build coverage comes from Intel ASoC ACPI match objects that import `SND_SOC_ACPI_INTEL_MATCH`. Runtime signals are `dev_dbg()` detection messages and final SOF topology filenames on platforms with listed ACPI devices.
