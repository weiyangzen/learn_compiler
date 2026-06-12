# Research: sources/linux/arch/mips/mm/c-r4k.c

## Purpose
This file is the main cache backend for R4K-style and many later MIPS CPUs, covering cache probing, flush strategy selection, DMA cache maintenance, coherency setup, and cache-error vector installation.

## Important APIs/Data Structures
Important APIs include `r4k_cache_init()`, the exported blast helpers `r4k_blast_dcache` and `r4k_blast_icache`, the numerous local/global flush callbacks installed into the generic cache table, DMA helpers `r4k_dma_cache_wback_inv()` and `r4k_dma_cache_inv()`, cache-probing helpers such as `probe_pcache()`, `probe_vcache()`, and `setup_scache()`, plus the PM notifier that reapplies coherency configuration after CPU power transitions.

## Control Flow
Control flow starts by probing primary, victim, and secondary caches from CP0 config registers and CPU IDs, applying CPU-specific errata and alias rules along the way. Setup then chooses line-size-specific blast functions, decides whether a flush can be local, needs a hit-based range operation, or requires cross-CPU IPI coordination, wires those callbacks into the global cache API, synthesizes clear/copy page routines, performs an initial whole-cache flush, programs coherency attributes, and installs a cache-error vector. Runtime flush paths repeatedly branch on cache inclusivity, aliasing, IPI safety, and size thresholds to choose between `INDEX` and `HIT` style operations.

## Dependencies
It depends on the generic cache-operation globals, page-code generation support, board cache-error setup hooks, CP0 cache/TLB configuration registers, SMP/IPI helpers, and a large set of CPU-feature and erratum predicates from MIPS architecture headers. Visible compile-time dependencies include `<linux/cpu_pm.h>`, `<linux/hardirq.h>`, `<linux/init.h>`, `<linux/highmem.h>`, `<linux/kernel.h>`, `<linux/linkage.h>`, `<linux/preempt.h>`, `<linux/sched.h>`, ....

## Integration Points
This backend is the central implementation behind the generic MIPS cache hooks declared in `cache.c`, integrates with `page.c` and `page-funcs.S` for generated page operations, uses `cex-gen.S` or `cex-sb1.S` for exception vectors, and is selected by several Kbuild options including `CONFIG_CPU_R4K_CACHE_TLB` and `CONFIG_CPU_SB1`.

## Risks
The risk profile is high because the file is dense with CPU-specific conditionals, erratum workarounds, and assumptions about cache inclusivity or aliasing. Small mistakes can cause silent data corruption, stale instruction fetches, or fatal cache exceptions that are difficult to debug because they depend on CPU family, SMP topology, and range size.

## Test/Build Signals
Build signals are successful compilation under multiple MIPS CPU configurations and correct object selection from `arch/mips/mm/Makefile`. Runtime signals include the cache-topology boot logs, generated clear/copy page debug messages, correct executable mapping behavior, and stable DMA/cache maintenance across the supported CPU families.
