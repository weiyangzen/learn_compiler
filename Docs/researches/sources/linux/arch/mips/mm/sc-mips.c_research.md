# Research: sources/linux/arch/mips/mm/sc-mips.c

## Purpose
Provides generic MIPS32/MIPS64 L2 cache support for processors that describe secondary-cache geometry through Config or CM/GCR registers. It also exposes optional L2 prefetch control.

## Important APIs/data structures
- DMA/cache hooks: `mips_sc_wback_inv()`, `mips_sc_inv()`.
- Prefetch hooks: `mips_sc_prefetch_enable()`, `mips_sc_prefetch_disable()`, `mips_sc_prefetch_is_enabled()`.
- Probe helpers: `mips_sc_is_activated()`, `mips_sc_probe_cm3()`, `mips_sc_probe()`.
- `mips_sc_ops` is the installed `bcache_ops`; `mips_sc_init()` probes and assigns `bcops`.
- Populates `current_cpu_data.scache` fields such as `linesz`, `sets`, `ways`, `waysize`, and `waybit`.

## Control flow
`mips_sc_init()` calls `mips_sc_probe()`, which first marks the secondary cache as absent, then either reads CM3 GCR registers or falls back to Config1/Config2 probing for classic MIPS32/64 CPUs. On success it derives cache geometry, clears the not-present flag, enables prefetch when supported, and installs the generic secondary-cache ops table.

## Dependencies
Depends on CPU-type detection, CP0 register access, GCR/CM helpers from `asm/mips-cps.h`, and generic cache blasting helpers from `asm/r4kcache.h`.

## Integration points
This is the common `bcops` backend for many non-legacy MIPS cores. `sc-debugfs.c` uses its prefetch hooks indirectly, and DMA/cache maintenance code consumes the registered ops table.

## Risks
Probe logic mixes architectural interpretation with platform conventions, and the code explicitly notes that Config2 bit assignments are not universally reliable. Wrong geometry values would poison all secondary-cache maintenance.

## Test/build signals
Behavior depends on runtime CPU type, CM revision, and platform machine type, especially for XBurst quirks. There are no local tests; successful boot, correct cache info in `current_cpu_data`, and functional DMA coherency are the main validation signals.
