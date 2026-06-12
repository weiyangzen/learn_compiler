# Research: sources/linux/arch/m68k/include/asm/atari_stram.h

## Purpose
This header defines the public API for managing Atari ST-RAM, which is a special memory region needed by some Atari hardware and DMA paths.

## Important APIs/Data Structures
The public allocation/translation APIs are `atari_stram_alloc`, `atari_stram_free`, `atari_stram_to_virt`, and `atari_stram_to_phys`. Internal lifecycle helpers are `atari_stram_init` and `atari_stram_reserve_pages`.

## Control Flow
There is no inline logic. Early boot code initializes the ST-RAM allocator and reserves pages, later drivers allocate buffers with an owner string, translate between physical and virtual addresses when programming hardware, and free buffers when done.

## Dependencies
The file depends on an implementation that tracks the ST-RAM pool and its physical-to-virtual mapping discipline.

## Integration Points
It integrates with Atari machine initialization and with DMA-capable drivers that specifically require ST-RAM rather than generic system memory.

## Risks
The interface exposes raw `void *` and `unsigned long` translations, so misuse can easily lead to freeing the wrong object or programming invalid bus addresses. Because ST-RAM is a constrained region, fragmentation and exhaustion are also likely operational concerns.

## Test/Build Signals
Build signals are straightforward inclusion by Atari memory-management and DMA users. Runtime signals are successful buffer allocation, valid translations, and stable DMA behavior for hardware that depends on ST-RAM.
