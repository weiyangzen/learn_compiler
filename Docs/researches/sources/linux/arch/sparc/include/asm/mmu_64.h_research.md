# Research: sources/linux/arch/sparc/include/asm/mmu_64.h

## Purpose
Defines the SPARC64 MMU context encoding, TSB layout, and `mm_context_t` contents including hugepage and ADI tag-storage support.

## Important APIs/Data Structures
- Context encoding macros: `CTX_NR_BITS`, `CTX_VERSION_SHIFT`, page-size selection fields, `CTX_VALID`, `CTX_HWBITS`, `CTX_NRBITS`.
- TSB definitions: `struct tsb`, `__tsb_insert`, `tsb_flush`, `tsb_init`, `struct tsb_config`, `MM_TSB_BASE`, `MM_TSB_HUGE`, `MM_NUM_TSBS`.
- ADI tag-storage descriptor `tag_storage_desc_t`.
- `mm_context_t` with lock, context value, huge/THP counters, TSB blocks/descriptors, `vdso`, `adi`, and tag-storage bookkeeping.

## Control Flow
MM initialization allocates and configures one or more TSBs, tracks the hardware context version/number, and updates TSB descriptors that are later handed to the hypervisor or CPU MMU code. ADI-enabled address spaces also carry extra tag-storage metadata.

## Dependencies
- Includes `asm/page.h` and `asm/hypervisor.h`.
- Feeds directly into `mmu_context_64.h`.

## Integration Points
SPARC64 context switching, TLB/TSB maintenance, hugepage support, and ADI swap/tag management all rely on this header.

## Risks
This file encodes hardware-facing bit layouts. Any change to context versioning, TSB descriptor shape, or ADI storage fields can break address-space validity checks or page-translation caching.

## Test/Build Signals
Build signal is successful SPARC64 MM compilation with or without hugepage support. Runtime signals are correct context rollover, TSB behavior, and ADI-backed process execution.
