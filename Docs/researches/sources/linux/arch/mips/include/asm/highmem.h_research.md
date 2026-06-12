# Research: sources/linux/arch/mips/include/asm/highmem.h

## Purpose
highmem.h: virtual kernel memory mappings for high memory. are not addressable by direct kernel virtual addresses. It primarily provides compile-time definitions and declarations for other architecture code.

## Important APIs/Data Structures
Exported entry points include `kmap_flush_tlb()`. The macro surface is anchored by `LAST_PKMAP`, `LAST_PKMAP_MASK`, `PKMAP_NR`, `PKMAP_ADDR`, `ARCH_HAS_KMAP_FLUSH_TLB`, `flush_cache_kmaps`, `arch_kmap_local_set_pte`, `arch_kmap_local_post_map`, `arch_kmap_local_post_unmap`.

## Control Flow
The header itself does not own a full execution path; instead it declares entry points such as `kmap_flush_tlb()`, and surrounding architecture code supplies the sequencing.

## Dependencies
Direct dependencies are `linux/bug.h`, `linux/interrupt.h`, `linux/uaccess.h`, `asm/cpu-features.h`, `asm/kmap_size.h`. Compile-time variation is controlled by `CONFIG_HIGHMEM`, `CONFIG_PHYS_ADDR_T_64BIT`, `CONFIG_MIPS_HUGE_TLB_SUPPORT`.

## Integration Points
Any MIPS architecture code needing these constants, types, or declarations integrates through this header.

## Risks
Bitfield and address definitions are easy to misuse because most semantics are macro-encoded and not type-checked. Configuration-gated sections increase the chance that uncommon MIPS builds drift without regular compile coverage. Since implementations live elsewhere, declaration drift can cause subtle ABI or prototype mismatches.

## Test/Build Signals
The header is 60 lines long, which suggests how much low-level contract surface downstream builds need to parse. Compile failures in includers are the first signal for signature, type, or inline-logic regressions. Meaningful coverage requires the matching MIPS configuration options to be enabled, not just generic builds.
