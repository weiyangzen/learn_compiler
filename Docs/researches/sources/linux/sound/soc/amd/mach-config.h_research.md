# Research: sources/linux/sound/soc/amd/mach-config.h

## Purpose

This header centralizes AMD ASoC machine configuration declarations. It defines configuration flags for SOF and legacy audio paths, the shared ACP PCI device ID, external ACPI machine tables, and a small `config_entry` structure used to match platform configuration against device and DMI data.

## Important APIs/Data Structures

The key macros are `FLAG_AMD_SOF`, `FLAG_AMD_SOF_ONLY_DMIC`, `FLAG_AMD_LEGACY`, and `FLAG_AMD_LEGACY_ONLY_DMIC`; each uses `BIT()` to define a flag bit. `ACP_PCI_DEV_ID` is defined as `0x15E2`.

The header declares several external `struct snd_soc_acpi_mach` arrays: generic AMD SOF machines, Rembrandt, Van Gogh, ACP6.3 SOF, ACP6.3 SoundWire, ACP6.3 SOF SoundWire, ACP7.0 SOF, ACP7.0 SoundWire, and ACP7.0 SOF SoundWire machine tables. `struct config_entry` contains `u32 flags`, `u16 device`, and `const struct dmi_system_id *dmi_table`.

## Control Flow

This file does not implement control flow. Consumers are expected to iterate or select `config_entry` values, compare `device` and optional DMI matches, inspect `flags`, and choose an appropriate ACPI machine table or legacy/SOF path.

## Dependencies

The header includes `<sound/soc-acpi.h>`, which provides `struct snd_soc_acpi_mach`. It also relies on kernel types and macros such as `u32`, `u16`, `BIT()`, and `struct dmi_system_id`, available through kernel headers in normal build contexts.

## Integration Points

This header integrates PCI ACP discovery with ALSA SoC ACPI machine selection. It is the bridge between platform identification, DMI quirks, SOF versus legacy driver choice, DMIC-only variants, and machine arrays for ACP6.3 and ACP7.0 SoundWire or SOF configurations. The same PCI device ID also appears in the ACP6.3 common header as `ACP_DEVICE_ID`.

## Risks

Flag semantics are compact and easy to combine incorrectly; callers must distinguish SOF-only-DMIC and legacy-only-DMIC cases from full SOF or legacy support. Extern machine arrays must be defined exactly once elsewhere or builds will fail at link time. DMI tables are pointer-based, so a missing or stale table can silently route hardware to a less specific configuration.

## Test/Build Signals

Build signals include successful compilation of consumers and successful linkage of every declared machine table that a build configuration references. Runtime signals include correct machine driver selection, expected DMIC/SoundWire/SOF device creation, and absence of fallback to an unintended legacy path on DMI-matched systems.
