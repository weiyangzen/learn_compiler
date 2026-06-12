# Research: sources/linux/sound/soc/Kconfig

## Purpose
This file is the top-level Kconfig entry for ALSA System-on-Chip audio. It enables the ASoC core, optional framework features, KUnit tests, USB offload support, and sources all supported platform, codec, SoundWire utility, and generic machine-driver Kconfig files.

## Important APIs and Data Structures
- `menuconfig SND_SOC` is the main tristate for ASoC and selects core ALSA support such as `SND_PCM` and `SND_JACK`.
- Helper symbols include `SND_SOC_AC97_BUS`, `SND_SOC_GENERIC_DMAENGINE_PCM`, `SND_SOC_COMPRESS`, `SND_SOC_TOPOLOGY`, and `SND_SOC_ACPI`.
- Test symbols include `SND_SOC_TOPOLOGY_KUNIT_TEST`, `SND_SOC_CARD_KUNIT_TEST`, `SND_SOC_UTILS_KUNIT_TEST`, and `SND_SOC_OPS_KUNIT_TEST`.
- `SND_SOC_USB` enables SoC-managed USB audio offload integration.

## Control Flow
When `SND_SOC` is enabled, Kconfig exposes shared framework features and then sources platform Kconfig files including `sound/soc/adi/Kconfig` and `sound/soc/amd/Kconfig`. It then sources SOF, codec, SoundWire utility, and generic machine-driver configuration.

## Dependencies
The file depends on ALSA core symbols, Kconfig source paths, and optional subsystems such as I2C, SPI, KUnit, USB audio, AC97, and SoundWire through selected or sourced symbols.

## Integration Points
The selected symbols align with `sources/linux/sound/soc/Makefile`, which builds `snd-soc-core.o`, optional test objects, ACPI helpers, USB offload support, and platform subdirectories.

## Risks
Because this is the root ASoC menu, dependency or select mistakes can cascade into broad build failures. Source ordering matters for symbol visibility, and unconditional sourcing assumes all referenced subsystem Kconfig files exist in the tree.

## Test and Build Signals
Signals include Kconfig parsing without missing source files, correct visibility of ADI and AMD options under `SND_SOC`, successful builds with optional topology/KUnit/USB settings, and absence of ASoC objects when `SND_SOC` is disabled.
