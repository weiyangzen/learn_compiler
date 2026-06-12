# Research: sources/linux/sound/hda/core/Kconfig

## Purpose
This Kconfig fragment defines the shared HD-audio core and related optional support used by controller and codec drivers. It also defines Intel DSP/NHLT/SoundWire ACPI helper configuration and a policy option for Baytrail/Cherrytrail SOF preference.

## Important APIs/Data Structures
- `SND_HDA_CORE` is the shared core tristate and selects `REGMAP`.
- `SND_HDA_DSP_LOADER`, `SND_HDA_ALIGNED_MMIO`, and `SND_HDA_COMPONENT` are helper booleans for optional features.
- `SND_HDA_I915` selects `SND_HDA_COMPONENT` for display-audio integration.
- `SND_HDA_EXT_CORE` is an extended HDA core tristate and selects `SND_HDA_CORE`.
- `SND_INTEL_DSP_CONFIG` selects ACPI NHLT, Intel NHLT fallback support, and SoundWire ACPI support when ACPI is enabled.
- `SND_INTEL_BYT_PREFER_SOF` is a user-visible policy toggle for Bay/Cherry Trail DSP-driver preference.

## Control Flow
There is no runtime control flow. The symbols determine which core object groups and helpers are built, and the `select` relationships ensure dependent support is present when a higher-level feature is enabled.

## Dependencies
The file depends on ALSA and platform symbols supplied elsewhere. `SND_INTEL_BYT_PREFER_SOF` depends on both SST Atom and SOF Baytrail platform support, reflecting that it only matters when both stacks are available.

## Integration Points
`core/Makefile` consumes these symbols to include `snd-hda-core`, extended core objects, i915/component helpers, Intel DSP configuration, NHLT, and SoundWire ACPI objects. Controller Kconfig files select several of these symbols, especially aligned MMIO and Intel DSP configuration.

## Risks
Because several helper symbols are selected by other drivers, incorrect dependencies can create build combinations that lack required headers or platform APIs. The Baytrail SOF preference changes driver arbitration behavior and therefore user-visible device binding. Keeping `SND_HDA_EXT_CORE` selecting `SND_HDA_CORE` is necessary because the extended core builds on base bus/device/controller support.

## Test/Build Signals
Build tests should cover `SND_HDA_CORE` alone, `SND_HDA_EXT_CORE`, i915/component-enabled builds, and Intel DSP configuration with and without ACPI. Kconfig UI should expose only `SND_INTEL_BYT_PREFER_SOF` as a visible policy option from this file.
