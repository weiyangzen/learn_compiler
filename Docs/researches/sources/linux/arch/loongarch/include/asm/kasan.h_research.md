# Research: sources/linux/arch/loongarch/include/asm/kasan.h

## Purpose
Defines the LoongArch-side contract for KASAN shadow/address tagging hooks. The file comment highlights valid address length.

## Important APIs/Data Structures
- macros/constants: KASAN_SHADOW_SCALE_SHIFT, KASAN_SHADOW_OFFSET, XRANGE_SHIFT, XRANGE_SHADOW_SHIFT, XRANGE_SHADOW_MASK, XRANGE_SIZE, XKPRANGE_UC_SEG, XKPRANGE_CC_SEG, XKPRANGE_WC_SEG, XKVRANGE_VC_SEG
- functions/hooks: addr_has_metadata, kasan_init, kasan_early_init

## Control Flow
Control flow is mostly inline or deferred through helper declarations such as addr_has_metadata, kasan_init, kasan_early_init. The header defines the sequencing rules and leaves the heavyweight implementation to architecture C or assembly code.

## Dependencies
- includes: <linux/linkage.h>, <linux/mmzone.h>, <asm/addrspace.h>, <asm/io.h>, <asm/pgtable.h>
- configuration toggles referenced directly: CONFIG_KASAN_SHADOW_OFFSET

## Integration Points
Integrated by the memory-management stack. Page-table setup, TLB management, direct-map access, sanitizers, and huge-page code all depend on these definitions being internally consistent.

## Risks
This header is reused widely enough that a local-looking change can ripple into many call sites. The main risk is ABI drift between the declared contract here and the architecture code that implements it.

## Test/Build Signals
Signals come from clean MM builds and from runtime paths that allocate page tables, switch address spaces, map pages, and trigger sanitizer or huge-page code without address faults.
