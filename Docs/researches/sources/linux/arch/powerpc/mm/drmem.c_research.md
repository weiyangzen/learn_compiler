# Research: sources/linux/arch/powerpc/mm/drmem.c

## Purpose
Implements parsing, storage, and device-tree update logic for pSeries dynamic reconfiguration memory (DRMEM) logical memory blocks. It is the architecture support layer for memory hotplug metadata represented in the firmware tree.

## Important APIs and Data Structures
- Main public helpers are `drmem_lmb_memory_max()`, `drmem_update_dt()`, `drmem_update_lmbs()`, `walk_drmem_lmbs_early()`, and `walk_drmem_lmbs()`.
- Global state lives in `struct drmem_lmb_info *drmem_info`, backing arrays of `struct drmem_lmb`, plus root cell counts and `in_drmem_update`.
- Core helpers include v1/v2 property walkers, DT property cloning, LMB-size initialization, and `drmem_init()` late init population.

## Control Flow
The file supports both `ibm,dynamic-memory` v1 and `ibm,dynamic-memory-v2` encodings. Early and normal walkers read root address/size cell counts, determine LMB size, parse property data into temporary `struct drmem_lmb` values, and invoke a caller-provided callback for each logical memory block.

Initialization (`drmem_init`) snapshots the firmware state into `drmem_info->lmbs`, while `drmem_update_dt()` performs the reverse transformation by rebuilding the DT property from the in-memory LMB array. `drmem_update_lmbs()` is the notifier-facing path that updates in-memory associativity indexes when firmware changes the DT externally.

## Dependencies
Depends on OF/FDT parsing, dynamic property update support, memblock, slab allocation, and PowerPC DRMEM definitions from `<asm/drmem.h>`. The pSeries-specific early walker is guarded by `CONFIG_PPC_PSERIES`.

## Integration Points
This file underpins pSeries memory hotplug/discovery flows that need a stable LMB table plus DT synchronization. Walkers are callback-driven so higher-level hotplug logic can inspect usability, flags, and associativity without re-parsing firmware formats.

## Risks
Supporting two firmware encodings and bidirectional synchronization creates drift risk: a mismatch between in-memory flags and DT encoding can break later hotplug operations. The `in_drmem_update` guard is also crucial; without it, self-originated DT updates could re-enter the notifier path and corrupt state.

## Test and Build Signals
`late_initcall(drmem_init)` is the main lifecycle hook. Distinct code paths are guarded by `CONFIG_PPC_PSERIES` and `CONFIG_OF_DYNAMIC`, and successful operation depends on the presence of `/ibm,dynamic-reconfiguration-memory` nodes and properties.
