# Research: sources/linux/arch/microblaze/include/asm/highmem.h

## Purpose
This header defines architecture-facing constants, declarations, or inline helpers for `sources/linux/arch/microblaze/include/asm/highmem.h`. It acts as a contract consumed by C or assembly code in the same architecture area. highmem.h: virtual kernel memory mappings for high memory Used in CONFIG_HIGHMEM systems for memory pages which are not addressable by direct kernel virtual addresses. Gerhard.Wichert@pdb.siemens.de Redesigned the x86 32-bit VM architecture to deal with up to 16 Terabyte physical memory. With current x86 CPUs we now support up to 64 Gigabytes physical RAM.

## Important APIs/Data Structures
Declared entry points/helpers: local_flush_tlb_page. Macro surface: _ASM_HIGHMEM_H, PKMAP_ORDER, LAST_PKMAP, PKMAP_BASE, LAST_PKMAP_MASK, PKMAP_NR, PKMAP_ADDR, flush_cache_kmaps, and 2 more.

## Control Flow
There is no runtime flow local to a header; instead it feeds call sites with declarations such as local_flush_tlb_page. Compile-time flow is shaped by macros like _ASM_HIGHMEM_H, PKMAP_ORDER, LAST_PKMAP, PKMAP_BASE, LAST_PKMAP_MASK, PKMAP_NR, PKMAP_ADDR, flush_cache_kmaps, and 2 more, which alter inlining, constants, or generated assembly interfaces.

## Dependencies
Direct includes: #include <linux/init.h>, #include <linux/interrupt.h>, #include <linux/uaccess.h>, #include <asm/fixmap.h>. Externally provided symbols referenced here: extern pte_t *pkmap_page_table. Downstream dependencies are the architecture C and assembly units that include this header and rely on its constants or declarations remaining synchronized.

## Integration Points
Its visible integration points are the declarations that other units consume, notably local_flush_tlb_page.

## Risks
Low-level address-translation or cache-state changes can fail catastrophically: a wrong constant or ordering bug here tends to show up as early boot hangs, silent memory corruption, or machine-specific faults rather than tidy error returns. Interrupt and timer paths are concurrency-sensitive; mistakes can deadlock the platform, lose interrupts, skew timekeeping, or create hard-to-reproduce edge cases under load. Header-level drift is easy to miss because breakage often appears in distant consumers; declarations, macros, and generated-offset assumptions must stay synchronized with assembly and C users.

## Test/Build Signals
This header is validated indirectly by successful compilation of its consumers. There are no local tests in the file; breakage usually appears as compile failures, assembler offset mismatches, or runtime faults in architecture code using these definitions.
