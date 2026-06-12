# Research: sources/linux/arch/arm/mach-omap2/common.c

## Purpose
This file provides the minimal shared memory-reservation hook for OMAP2+ machines. It coordinates secure RAM reservation and barrier-memory reservation during early boot.

## Important APIs/Data Structures
The only functions are the weak stub `omap_secure_ram_reserve_memblock()` and the public init-time helper `omap_reserve()`. There are no local structs.

## Control Flow
`omap_secure_ram_reserve_memblock()` is a weak default implementation returning success when no SoC-specific secure-RAM reservation exists. `omap_reserve()` then calls `omap_secure_ram_reserve_memblock()` followed by `omap_barrier_reserve_memblock()`, sequencing the early memblock reservations for OMAP boot.

## Dependencies
It depends on `common.h` for the barrier reservation declaration and `omap-secure.h` for secure-memory integration.

## Integration Points
Machine init code can call `omap_reserve()` during early boot reservation. SoC-specific code may override the weak secure-RAM stub with a stronger implementation elsewhere in the build.

## Risks
The main risk is hidden override behavior: a missing strong definition leaves secure-RAM reservation as a no-op, which may be correct or may silently skip a required reservation on some configurations. The file is otherwise intentionally minimal.

## Test/Build Signals
Build signals are successful linkage either with the weak symbol alone or with a stronger replacement elsewhere. Runtime signals are correct memblock reservations early in boot and no overlap with later kernel allocations.
