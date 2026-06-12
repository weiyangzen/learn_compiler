# Research: sources/linux/arch/xtensa/mm/kasan_init.c

**Purpose**
Brings up the Xtensa KASAN shadow map in two phases: an early shadow backed by one shared page and a full writable shadow for the vmalloc-to-KSEG range.

**Important APIs/Data Structures**
- `kasan_early_init()`, internal `populate()`, and `kasan_init()`.

**Control Flow**
`kasan_early_init()` points all early shadow PMDs at a shared early shadow PTE page backed by `kasan_early_shadow_page`. Later `kasan_init()` allocates real shadow backing pages for the vmalloc through bypass-KSEG range, installs PMDs, flushes TLBs, zeroes shadow memory, write-protects and re-zeroes the early shadow page, then enables normal KASAN reporting with `kasan_init_generic()`.

**Dependencies**
- Linux KASAN, memblock, init task state, and Xtensa MMU/TLB helpers.

**Integration Points**
- Sequenced by `kernel/setup.c` around early MMU initialization and before normal paging is fully live.
- Depends on the sanitizer exclusions in `mm/Makefile`.

**Risks**
- KASAN is initializing its own page tables and metadata, so instrumentation or allocation mistakes can recurse catastrophically.
- Shadow range assumptions must remain aligned with the Xtensa virtual-memory layout.

**Test/Build Signals**
- Build signal: only built with `CONFIG_KASAN`, and KASAN sanitization is explicitly disabled for this file.
- Runtime signal: `pr_debug` logs the populated shadow ranges; later KASAN reports depend on this setup being correct.
