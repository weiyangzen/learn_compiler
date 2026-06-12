# Research: sources/linux/sound/soc/intel/common/sof-function-topology-lib.h

## Purpose

This header declares the SOF SoundWire function-topology helper used by Intel machine drivers.

## Important APIs and Data Structures

- `sof_sdw_get_tplg_files(struct snd_soc_card *card, const struct snd_soc_acpi_mach *mach, const char *prefix, const char ***tplg_files, bool best_effort)` is the single exported API.
- The include guard is `_SND_SOC_ACPI_INTEL_GET_TPLG_H`.

## Control Flow

The header has no runtime control flow; it exposes the function prototype so callers can link against the implementation in `sof-function-topology-lib.c`.

## Dependencies

Consumers must include or already declare `struct snd_soc_card` and `struct snd_soc_acpi_mach` through ASoC and ACPI headers.

## Integration Points

Intel SOF SoundWire machine code includes this header when it needs split topology file discovery based on card links and ACPI machine parameters.

## Risks

Prototype changes must stay synchronized with the C file and all callers. The pointer-to-array argument requires callers to pass valid writable storage for generated filename pointers.

## Test and Build Signals

Build signals are successful compilation of callers that include the header and successful resolution of `sof_sdw_get_tplg_files()` at link time.
