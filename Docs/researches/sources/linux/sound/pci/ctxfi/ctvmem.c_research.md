# Research: sources/linux/sound/pci/ctxfi/ctvmem.c

## Purpose
This file implements device virtual memory management for ctxfi transport. It allocates page table pages, tracks free/used device logical address ranges, maps ALSA SG buffer pages into the device page table, and releases mappings.

## Important APIs and Data Structures
`struct ct_vm` and `struct ct_vm_block` are defined in `ctvmem.h`. Public functions are `ct_vm_create()` and `ct_vm_destroy()`. Internal callbacks installed into `struct ct_vm` are `ct_vm_map()`, `ct_vm_unmap()`, and `ct_get_ptp_phys()`.

## Control Flow
`ct_vm_create()` allocates the VM object, page table pages, initializes free/used lists, and creates one initial free block covering the available address space. `ct_vm_map()` requests a free block, converts substream SG buffer offsets to DMA addresses, and writes page table entries. `ct_vm_unmap()` returns a block to the free list. `put_vm_block()` reinserts and coalesces adjacent free blocks. `ct_vm_destroy()` frees list nodes and page table pages.

## Dependencies
The file depends on `ctvmem.h`, `ctatc.h`, Linux memory/list/mutex APIs, ALSA PCM SG helpers, and ALSA DMA page allocation.

## Integration Points
The ATC/transport layer uses this VM object when preparing PCM buffers and passes the page table physical address to hardware initialization in `cthw20k2.c`.

## Risks
The block allocator assumes page-aligned sizes and uses a single page table page (`CT_PTP_NUM`). `ct_vm_create()` does not fail if the initial free block allocation fails after page table allocation, leaving a VM with no free list entry. Callers must ensure hardware no longer uses mappings before destroying the VM.

## Test and Build Signals
Build signals include successful compilation with ALSA DMA and SG APIs. Runtime signals include successful PCM buffer mapping, correct transport DMA, no address-space exhaustion under normal use, and clean unmap/destroy with no leaks.
