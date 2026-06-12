# Research: sources/linux/arch/powerpc/include/asm/drmem.h

## Purpose
Defines the logical-memory-block representation and iteration/update helpers used for pSeries dynamic memory (DLPAR/DRMEM) management.

## Important APIs/data structures
Core structures are `struct drmem_lmb`, `struct drmem_lmb_info`, `struct of_drconf_cell_v1`, and `struct of_drconf_cell_v2`. Important helpers include `drmem_lmb_next()`, `for_each_drmem_lmb*` iteration macros, reservation helpers, `drmem_lmb_size()`, `walk_drmem_lmbs()`, `drmem_update_dt()`, and pSeries-only early scan/update hooks.

## Control flow
Iteration macros walk the global `drmem_info` array; every 16 elements, `drmem_lmb_next()` calls `cond_resched()` to avoid monopolizing the CPU while firmware-heavy DLPAR operations run. Update paths parse device-tree `ibm,dynamic-memory` properties and refresh the in-memory LMB view.

## Dependencies
Depends on `linux/sched.h` and forward-declared OF types. Some functionality is gated by `CONFIG_PPC_PSERIES`.

## Integration points
Used by PowerPC memory hotplug, dynamic reconfiguration, and firmware/device-tree synchronization code.

## Risks
This header encodes both on-wire DT formats and in-kernel state. Reservation and associativity flags must stay consistent across updates or hotplug/remove operations can act on the wrong memory blocks.

## Test/build signals
Build signals are hotplug/DLPAR compilation. Runtime confidence comes from memory add/remove operations, DT updates, and fair scheduling during long firmware walks.
