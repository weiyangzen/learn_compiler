# Research: sources/linux/sound/soc/intel/common/soc-acpi-intel-sdca-quirks.c

## Purpose
This file implements an Intel ACPI/SoundWire machine-check helper for SDCA device quirks, currently focused on identifying RT712 VB devices.

## Important APIs/Data Structures
It exports `snd_soc_acpi_intel_sdca_is_device_rt712_vb()` in namespace `SND_SOC_ACPI_INTEL_SDCA_QUIRKS`. The function expects a `struct sdw_intel_ctx *` argument and scans `ctx->peripherals` with `sdca_device_quirk_match(..., SDCA_QUIRKS_RT712_VB)`.

## Control Flow
If the context pointer is null, the helper returns false. Otherwise it iterates over all SoundWire peripherals and returns true on the first RT712 VB quirk match; if none match, it returns false. Match-table entries use this as a `machine_check` filter where false means skip the entry.

## Dependencies
It includes `linux/soundwire/sdw_intel.h`, `sound/sdca.h`, `sound/soc-acpi.h`, and its local header. It imports namespace `SND_SOC_SDCA` for the SDCA quirk matcher.

## Integration Points
Newer platform match files such as MTL, LNL, and PTL use this helper to distinguish RT712 VB variants in SoundWire machine tables.

## Risks
The helper's argument is not the traditional `snd_soc_acpi_mach` pointer; callers must pass `sdw_intel_ctx`. A null or incomplete peripheral list causes conservative rejection. Namespace import/export alignment is required for modular builds.

## Test/Build Signals
Build signals include namespace export and import resolving. Runtime signals include VB-specific machine entries being accepted only when at least one peripheral matches `SDCA_QUIRKS_RT712_VB`.
