# Research: sources/linux/arch/m68k/atari/stram.c

## Purpose
Implements an allocator for Atari ST-RAM, reserving a configurable pool for drivers that require allocations from that specific memory type.

## Important APIs/Data Structures
Defines `atari_stram_init()`, `atari_stram_reserve_pages()`, `atari_stram_map_pages()`, exported conversion helpers `atari_stram_to_virt()` and `atari_stram_to_phys()`, allocator `atari_stram_alloc()`, freer `atari_stram_free()`, root resource `stram_pool`, `pool_size`, and `stram_virt_offset`.

## Control Flow
Early `stram_pool=` parsing sets pool size. `atari_stram_init()` determines whether the kernel itself resides in ST-RAM. If it does, `atari_stram_reserve_pages()` obtains the pool from memblock; otherwise `atari_stram_map_pages()` ioremaps a low physical ST-RAM region and records a virtual offset. Allocations reserve page-aligned subresources from `stram_pool`, and frees release them.

## Dependencies
Depends on m68k memory map arrays, memblock, ioremap, generic resource management, and Atari machine detection.

## Integration Points
Called from `config_atari()` very early, then from generic setup and arch initcall phases. Drivers that need ST-RAM use the exported allocation and translation helpers.

## Risks
The allocator assumes ST-RAM always exists and panics otherwise. The split behavior for kernel-in-ST-RAM versus alternate-RAM kernels is easy to regress. Because page 0 is skipped in the mapped case, callers must not assume a zero-based pool.

## Test/Build Signals
Built for all Atari kernels. Validation is successful pool reservation, correct address translation, and reliable allocations for ST-RAM-constrained drivers.
