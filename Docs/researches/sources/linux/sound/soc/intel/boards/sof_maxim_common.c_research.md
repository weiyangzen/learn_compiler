# Research: sources/linux/sound/soc/intel/boards/sof_maxim_common.c

## Purpose
This file provides shared Maxim amplifier helpers for Intel SOF machine drivers. It supports MAX98373, MAX98390, MAX98357A, and MAX98360A speaker configurations.

## Important APIs and Data Structures
Exports include `max_98373_dai_link()`, `max_98373_set_codec_conf()`, `max_98390_dai_link()`, `max_98390_set_codec_conf()`, `max_98357a_dai_link()`, and `max_98360a_dai_link()`. Static component, codec_conf, DAPM widget/control/route, TDM mask, and ops arrays define each amp family. `get_num_codecs()` counts ACPI codec instances.

## Control Flow
DAI-link helpers attach codec components, init callbacks, and ops. Init callbacks add speaker DAPM controls/routes based on the detected codec count. MAX98373 hw_params validates topology TDM slots and ACPI vmon/imon slots, then programs TDM slots; trigger toggles DAPM speaker pins. MAX98390 programs fixed TDM masks for two or four amps.

## Dependencies
The file depends on ASoC, ACPI enumeration, SOF DAI helpers for BCLK/TDM slots, Intel SoC quirk helpers, and Maxim codec driver expectations for DAI names and ACPI properties.

## Integration Points
SOF headset-codec board drivers call these helpers after generic link creation when ACPI amp detection selects a Maxim amp. Codec_conf prefixes bind DAPM routes to physical left/right or woofer/tweeter devices.

## Risks
Codec-count validation is runtime-only; invalid counts can leave partially filled links. MAX98373 TDM masks depend on ACPI slot properties not overlapping and fitting topology slot count. CML-specific MAX98390 prefix compatibility must remain aligned with userspace control names.

## Test and Build Signals
Build requires Maxim ACPI HID macros and the exported namespace. Runtime validation includes correct number of amp codecs, successful TDM slot programming, expected speaker pin controls, and no invalid codec-count or slot-mismatch logs.
