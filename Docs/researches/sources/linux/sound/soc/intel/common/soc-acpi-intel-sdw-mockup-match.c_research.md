# Research: sources/linux/sound/soc/intel/common/soc-acpi-intel-sdw-mockup-match.c

## Purpose
This file defines reusable SoundWire mockup link-address tables for Intel ASoC match tests and placeholder platform entries.

## Important APIs/Data Structures
It exports four `const struct snd_soc_acpi_link_adr` arrays: `sdw_mockup_headset_1amp_mic`, `sdw_mockup_headset_2amps_mic`, `sdw_mockup_mic_headset_1amp`, and `sdw_mockup_multi_func`. Supporting endpoint and ADR device tables model headset, amplifier, microphone, stereo grouped amps, and a multi-function jack/amp/DMIC device.

## Control Flow
The file is declarative. Platform match files reference one of the exported arrays in a `links` field, while their machine table provides the active `link_mask` and topology filename.

## Dependencies
It includes `sound/soc-acpi.h`, `sound/soc-acpi-intel-match.h`, and its local header. It depends on SoundWire ADR and endpoint structure definitions.

## Integration Points
CNL, NVL, PTL, and other platform files can use these mockup arrays to exercise generic SoundWire matching and `sof_sdw` topology paths without defining local mock devices.

## Risks
Mockup ADR values are synthetic; production tables should not accidentally rely on them for real hardware. Group IDs and aggregation positions are still meaningful for machine-driver behavior during tests, so changes can affect mockup topology validation.

## Test/Build Signals
Build signals include exported mockup arrays resolving in platform match files. Runtime/test signals include mock SoundWire enumeration matching the expected link masks and selecting the platform topology that references these arrays.
