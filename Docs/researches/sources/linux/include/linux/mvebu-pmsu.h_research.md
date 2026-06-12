# Research: sources/linux/include/linux/mvebu-pmsu.h

## Purpose
This header exposes a minimal Marvell EBU PMSU dynamic frequency scaling request hook. It lets CPU-related code ask platform power-management support to handle DFS for a given CPU.

## Important APIs/Data Structures
- `mvebu_pmsu_dfs_request(int cpu)` is the only API.
- When `CONFIG_MACH_MVEBU_V7` is disabled, the inline stub returns `-ENODEV`.

## Control Flow
Configuration determines whether callers link to a real PMSU implementation or the no-device stub. Callers pass a CPU number and receive an integer status.

## Dependencies
The header relies on errno definitions from normal kernel include context. It has no explicit includes in this subset.

## Integration Points
It integrates Marvell ARM platform power management with CPU frequency or platform-specific scaling paths that need to request PMSU DFS.

## Risks
Callers must handle `-ENODEV` on non-MVEBU builds. The header does not validate CPU IDs; the implementation must reject invalid CPUs or unsupported topology.

## Test/Build Signals
Build matrix coverage should include `CONFIG_MACH_MVEBU_V7` enabled and disabled. Runtime signals include successful DFS requests on supported SoCs and graceful failure on unsupported configurations.
