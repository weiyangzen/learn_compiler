# Research: sources/linux/arch/sparc/kernel/cpumap.h

## Purpose
Declares the public CPU-mapping API used by SPARC code and provides UP fallbacks.

## Important APIs/Data Structures
- On SMP builds, declares `cpu_map_rebuild()` and `map_to_cpu()` and aliases `cpu_map_init()` to `cpu_map_rebuild()`.
- On non-SMP builds, defines `cpu_map_init()` as a no-op and `map_to_cpu()` as `raw_smp_processor_id()`.

## Control Flow
Callers invoke `cpu_map_init()` or `map_to_cpu()` without caring whether the build is SMP or UP; the header selects the correct implementation at compile time.

## Dependencies
Depends on `CONFIG_SMP` and `raw_smp_processor_id()` availability.

## Integration Points
Public companion to `cpumap.c` for topology-aware CPU assignment users inside the SPARC port.

## Risks
Low complexity, but callers must understand that the non-SMP fallback intentionally collapses mapping to the current CPU.

## Test/Build Signals
Build signal is correct API shape under SMP and UP configurations.
