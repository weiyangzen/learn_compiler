# Research: sources/linux/arch/powerpc/mm/init_32.c

## Purpose
Implements 32-bit PowerPC MMU bring-up after early platform discovery. It sizes low memory, initializes hardware mappings, sets up early `ioremap` space, transitions out of boot text mappings, and enables KASAN/KUP features.

## Important APIs and Data Structures
- Main entry point is `MMU_init()`.
- It updates global memory sizing variables such as `total_memory`, `total_lowmem`, `lowmem_end_addr`, `__max_low_memory`, and `ioremap_bot`.
- It delegates substantial hardware-specific work to hooks declared in `mmu_decl.h`, including `MMU_init_hw()`, `mapin_ram()`, and `adjust_total_lowmem()`.

## Control Flow
`MMU_init()` computes DRAM size from memblock and `memstart_addr`, caps lowmem against architecture/platform limits, and lets e500-style hardware further constrain mapable RAM. It then initializes MMU hardware, maps RAM into kernel virtual space, seeds the early top-down `ioremap` allocator, tears down boot text mappings if present, runs `kasan_mmu_init()`, enables KUAP/KUEP, patches MMU feature fixups, and finally relaxes memblock allocation limits to the full linear map.

## Dependencies
Depends on memblock, platform progress callbacks, architecture mapping helpers, boot text support, KASAN, KUP, and fixup patching. The exact mapping strategy comes from subarchitecture implementations in the nohash or hash backends.

## Integration Points
This is the central handoff from platform setup to a live 32-bit kernel virtual memory environment. It initializes globals later used by mem, ioremap, KASAN, DMA, and page allocator code.

## Risks
The function assumes subarchitecture hooks honor the temporary mapping constraints in early boot. Mis-sizing lowmem or misordering KASAN/KUP activation relative to mapping setup can break boot on hardware that relies on strict mapping geometry.

## Test and Build Signals
The routine is wired into 32-bit boot flows rather than through explicit initcall macros. Notable compile-time branches depend on `CONFIG_PPC_85xx`, `CONFIG_BOOTX_TEXT`, `CONFIG_HIGHMEM`, and KASAN/KUP configuration.
