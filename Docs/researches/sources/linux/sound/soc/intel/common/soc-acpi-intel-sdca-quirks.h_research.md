# Research: sources/linux/sound/soc/intel/common/soc-acpi-intel-sdca-quirks.h

## Purpose
This header declares the Intel ACPI SDCA quirk helper used by SoundWire machine-match tables.

## Important APIs/Data Structures
It declares `bool snd_soc_acpi_intel_sdca_is_device_rt712_vb(void *arg);` and provides an include guard `_SND_SOC_ACPI_INTEL_SDCA_QUIRKS`.

## Control Flow
The header has no runtime control flow. Including files call the declared helper as a `machine_check` predicate in `struct snd_soc_acpi_mach` entries.

## Dependencies
It relies on the including translation unit already having the `bool` type available through kernel headers. The implementation lives in `soc-acpi-intel-sdca-quirks.c`.

## Integration Points
MTL, LNL, PTL, and similar SoundWire match files include this header when they need RT712 VB filtering.

## Risks
The function takes `void *` because machine-check call sites pass context-specific data; misuse with the wrong pointer type will silently fail or misbehave. The header does not include the namespace information; module imports are handled in C files.

## Test/Build Signals
Build signals include successful prototype resolution in match files. Link-time signals include the implementation symbol being available under the expected namespace.
