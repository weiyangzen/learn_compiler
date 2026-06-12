# Research: sources/linux/sound/soc/sof/sof-acpi-dev.c

## Purpose
Provides generic ACPI platform-device glue for SOF DSP descriptors.

## Important APIs/Data Structures
Exports `sof_acpi_pm`, `sof_acpi_probe()`, and `sof_acpi_remove()` in namespace `SND_SOC_SOF_ACPI_DEV`. Uses `struct sof_dev_desc`, `struct snd_sof_pdata`, firmware/topology path module parameters, and ACPI debug flags.

## Control Flow
Probe allocates SOF platform data, validates descriptor ops, records IPC defaults and optional deprecated fw/tplg paths, sets a probe-complete callback, then calls `snd_sof_device_probe()`. Probe completion enables autosuspend runtime PM unless disabled. Remove disables runtime PM and calls `snd_sof_device_remove()`.

## Dependencies
Depends on ACPI/platform device APIs, SOF core probe/remove, SOF PM callbacks, and Intel ACPI matching includes.

## Integration Points
ACPI-specific SOF platform drivers call `sof_acpi_probe()` with a matched descriptor and use exported `sof_acpi_pm` for PM.

## Risks
Descriptor without ops is rejected. Deprecated module parameters still feed IPC file profile base and can override expected firmware/topology paths. Debug flag can disable runtime PM coverage.

## Test/Build Signals
Validation includes ACPI match probe, runtime PM enable/autosuspend, system and runtime suspend/resume callbacks, and remove cleanup.
