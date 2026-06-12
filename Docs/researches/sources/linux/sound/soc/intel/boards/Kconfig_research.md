# Research: sources/linux/sound/soc/intel/boards/Kconfig

## Purpose
This Kconfig file defines the Intel ASoC machine-driver configuration menu. It gates board drivers behind Intel SST/SOF top-level support and exposes per-platform/per-codec tristate options for Haswell, Broadwell, Baytrail, Cherrytrail, Braswell, Apollo Lake, Gemini Lake, Comet Lake, Elkhart Lake, and SoundWire systems.

## Important APIs/Data Structures
- `menuconfig SND_SOC_INTEL_MACH` is the top-level switch for Intel machine drivers.
- Common hidden tristates such as `SND_SOC_INTEL_HDA_DSP_COMMON`, `SND_SOC_INTEL_SOF_*_COMMON`, and `SND_SOC_INTEL_SOF_BOARD_HELPERS` model shared helper modules selected by later machine drivers.
- Board symbols in this work item include `SND_SOC_INTEL_BDW_RT5650_MACH`, `SND_SOC_INTEL_BDW_RT5677_MACH`, `SND_SOC_INTEL_BROADWELL_MACH`, `SND_SOC_INTEL_BYTCR_RT5640_MACH`, `SND_SOC_INTEL_BYTCR_RT5651_MACH`, `SND_SOC_INTEL_BYTCR_WM5102_MACH`, `SND_SOC_INTEL_CHT_BSW_RT5645_MACH`, `SND_SOC_INTEL_CHT_BSW_MAX98090_TI_MACH`, `SND_SOC_INTEL_CHT_BSW_NAU8824_MACH`, `SND_SOC_INTEL_BYT_CHT_CX2072X_MACH`, `SND_SOC_INTEL_BYT_CHT_DA7213_MACH`, `SND_SOC_INTEL_BYT_CHT_ES8316_MACH`, and `SND_SOC_INTEL_BYT_CHT_NOCODEC_MACH`.

## Control Flow
The menu is conditionally entered when `SND_SOC_INTEL_MACH` is enabled. Nested `if` blocks narrow visibility by DSP family: CATPT/Broadwell, SST Atom or SOF Baytrail, SST Atom only, SOF Apollo Lake, SOF HDA, and SoundWire. Each visible board option adds dependency constraints and selects codec or helper drivers.

## Dependencies
The listed board drivers mostly depend on I2C, ACPI, Intel LPSS, and in some cases GPIOLIB, SPI, MFD Arizona/WM5102, HDA HDMI, SOUNDWIRE, or compile-test fallbacks. Codec dependencies are selected rather than required manually, for example `SND_SOC_RT5640`, `SND_SOC_RT5651`, `SND_SOC_RT5645`, `SND_SOC_RT5677`, `SND_SOC_WM5102`, `SND_SOC_MAX98090`, `SND_SOC_TS3A227E`, `SND_SOC_NAU8824`, `SND_SOC_CX2072X`, `SND_SOC_DA7213`, and `SND_SOC_ES8316`.

## Integration Points
The symbols defined here are consumed by the sibling Makefile to build the corresponding object modules. They also encode which codec drivers and shared modules must be present for each machine driver to probe successfully.

## Risks
Incorrect dependency or `select` choices can create unbuildable combinations, missing codec symbols, or hidden runtime probe failures on systems whose ACPI match tables instantiate a platform device. The broad condition `if SND_SOC_INTEL_MACH && (SND_SOC_SOF_INTEL_COMMON || !SND_SOC_SOF_INTEL_COMMON)` is always true after the top-level gate and mainly preserves menu structure rather than filtering.

## Test/Build Signals
A useful build signal is whether each enabled `CONFIG_SND_SOC_INTEL_*_MACH` maps to a Makefile object and selects the codec driver referenced by its C file. Compile-test coverage depends on dependency alternatives such as `|| COMPILE_TEST`, but real hardware paths still require ACPI, LPSS, clocks, GPIO descriptors, and codec devices.
