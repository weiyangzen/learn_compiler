# Research: sources/linux/sound/soc/intel/common/soc-acpi-intel-hda-match.c

## Purpose
This file provides a generic HDA+ACPI machine table for Intel DSP platforms that use the generic HDA DSP machine driver.

## Important APIs/Data Structures
It exports `snd_soc_acpi_intel_hda_machines`. The single concrete entry uses `drv_name = "skl_hda_dsp_generic"`, topology base `sof-hda-generic`, and `SND_SOC_ACPI_TPLG_INTEL_DMIC_NUMBER` to add a DMIC-count suffix at runtime.

## Control Flow
The `.id` field is intentionally unused; platform driver-selection code can use this generic table entry when HDA DSP probing is selected. Topology naming is completed dynamically using the DMIC-number quirk mask.

## Dependencies
It includes Intel ASoC ACPI match headers and declares module license/description metadata.

## Integration Points
The exported array provides a fallback/common HDA DSP machine selection path for Intel audio drivers. It is linked through the common match Makefile.

## Risks
Because `.id` is not used, this entry must only be reached from code that has already determined a generic HDA DSP machine is appropriate. Incorrect DMIC count detection would select a wrong topology suffix.

## Test/Build Signals
Build signals include exported `snd_soc_acpi_intel_hda_machines` and module metadata. Runtime signals include generic HDA DSP card creation and successful loading of the generated `sof-hda-generic*` topology.
