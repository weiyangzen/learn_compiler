# Research: sources/linux/sound/hda/codecs/side-codecs/cs35l41_hda.h

## Purpose
This header defines the shared state and public interface for the CS35L41 HDA side-codec driver used by I2C/SPI frontends and HDA component binding.

## Important APIs/Data Structures
Important constants include `CS35L41_MAX_ACCEPTABLE_SPI_SPEED_HZ`, `DEFAULT_AMP_GAIN_PCM`, and `DEFAULT_AMP_GAIN_PDM`. Data structures include packed calibration containers `struct cs35l41_amp_cal_data` and `struct cs35l41_amp_efi_data`, enums for speaker position, GPIO function, control bus, and HALO DSP state, plus the central `struct cs35l41_hda`. That structure stores device/regmap/GPIO/IRQ state, hardware config, HDA codec pointer, component index/channel index, firmware flags, DSP object, ACPI device, bus type, tuning gain, calibration data, and synchronization objects.

## Control Flow
Bus frontends include this header, create a regmap, and call `cs35l41_hda_probe()` with device name, instance ID, IRQ, regmap, and bus type. They call `cs35l41_hda_remove()` during teardown and use `cs35l41_hda_pm_ops` for PM callbacks. ACPI/property parsing and speaker-ID helpers are declared for shared use.

## Dependencies
The header depends on Linux ACPI, EFI, regulator, GPIO, device, CS35L41 ASoC definitions, Cirrus amp calibration library, Cirrus DSP firmware APIs, and WMFW definitions. The structures assume kernel regmap, GPIO descriptor, HDA codec, ACPI, workqueue, mutex, and DSP types are available through these includes or included dependencies.

## Integration Points
This is the API boundary between CS35L41 HDA core logic and its bus transport modules. It also exposes PM ops and helper functions to integrate with the kernel driver model, HDA component playback hooks, ACPI property parsing, and speaker-ID selection.

## Risks
`struct cs35l41_hda` contains state touched by probe, component bind, playback hooks, workqueue firmware loading, IRQ handlers, and PM callbacks; updates require careful locking with `fw_mutex` and runtime PM rules. Enum values for GPIO function and bus type must match property parsing and bus frontend usage. Packed calibration structures must remain ABI-compatible with EFI calibration data.

## Test/Build Signals
Build signals include successful compilation of CS35L41 core and bus frontend modules against this header. Runtime signals include correct probe/remove entry use, PM callback registration, valid ACPI parse results, and stable firmware/playback state transitions using the declared shared structure.
