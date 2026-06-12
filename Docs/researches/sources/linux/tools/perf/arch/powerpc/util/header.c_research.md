# Research: sources/linux/tools/perf/arch/powerpc/util/header.c

## Purpose
- Provides PowerPC CPU identification and runtime metric parameters for perf headers and metric evaluation.

## Important APIs/Data Structures
- `get_cpuid()` writes `PVR_VER,PVR_REV` from the processor version register.
- `get_cpuid_str()` returns a hex PVR string, using a compatibility-mode sentinel when needed.
- `arch_get_runtimeparam()` reads socket or cores-per-chip counts for metrics.
- `is_compat_mode()` compares auxv platform and base-platform strings.

## Control Flow
- CPU ID reads the PVR SPR and formats version/revision or full hex PVR depending on the API.
- Compatibility mode substitutes `0x00ffffff` so generic compat PMU events can be selected.
- Runtime parameters choose a sysfs path based on metric aggregation mode and default to 1 on read failure.

## Dependencies
- Depends on PowerPC SPR access macros, auxv `AT_PLATFORM`/`AT_BASE_PLATFORM`, perf metric structures, and sysfs helpers.
- Uses the local `utils_header.h` macros for PVR extraction.

## Integration Points
- Feeds perf.data header CPU ID and PMU events JSON matching.
- Supports metric formulas that need runtime topology values.

## Risks
- Auxv strings are cast from integer values and assumed valid, so unusual libc/platform behavior could affect compatibility detection.
- The runtime parameter path is built with `strcat()` into a fixed buffer and assumes known suffixes only.

## Test/Build Signals
- Build signal is successful PowerPC perf compilation.
- Runtime signals include correct PVR strings in perf headers and metric values changing with sysfs topology data.
