# Research: sources/linux/tools/perf/arch/arm/Makefile

## Purpose
Provides ARM-specific perf build configuration.

## Important APIs/Data Structures
- Sets `PERF_HAVE_JITDUMP := 1`, enabling JIT dump support for this architecture when higher-level config allows it.

## Control Flow
This file is included by the main perf configuration/build when `SRCARCH=arm`; it simply assigns the architecture capability variable.

## Dependencies
Depends on inclusion from `Makefile.config` or `Makefile.perf` arch-specific include logic.

## Integration Points
Feeds `PERF_HAVE_JITDUMP` into feature configuration, allowing JIT dump code paths to be built if libelf support is available.

## Risks
The file is intentionally minimal; any ARM-specific build requirements added elsewhere must not be expected here unless explicitly included.

## Test/Build Signals
`SRCARCH=arm` builds should see JIT dump capability considered during `Makefile.config` processing.
