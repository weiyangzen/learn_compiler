# Research: sources/linux/tools/perf/arch/arm64/Makefile

## Purpose
Provides ARM64-specific perf build configuration.

## Important APIs/Data Structures
- Sets `PERF_HAVE_JITDUMP := 1`, enabling JIT dump capability when supported dependencies are present.

## Control Flow
Included for `SRCARCH=arm64`; it performs a single variable assignment.

## Dependencies
Depends on perf's arch Makefile inclusion path.

## Integration Points
Feeds `PERF_HAVE_JITDUMP` into `Makefile.config`, which conditionally enables JIT dump support with libelf.

## Risks
The file intentionally contains no other ARM64 build policy; future arch requirements must be added explicitly.

## Test/Build Signals
ARM64 perf configuration should consider JIT dump support and define related config when dependencies allow.
