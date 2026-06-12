# Research: sources/linux/arch/loongarch/include/asm/fixmap.h

## Purpose
Defines the LoongArch-side contract for fixed virtual mapping layout. The file comment highlights fixmap.h: compile-time virtual memory allocation copyright (c) 2020-2022 loongson technology corporation limited.

## Important APIs/Data Structures
- macros/constants: NR_FIX_BTMAPS, FIXADDR_SIZE, FIXADDR_START, FIXMAP_PAGE_IO
- enums: fixed_addresses
- functions/hooks: __set_fixmap, fixrange_init

## Control Flow
There is little executable flow in this header. Its main effect is to shape how other LoongArch code compiles, what constants it uses, and which externally implemented helpers it is allowed to call.

## Dependencies
- includes: <linux/threads.h>, <asm/kmap_size.h>, <asm-generic/fixmap.h>
- configuration toggles referenced directly: CONFIG_HIGHMEM
- externally provided symbols: __set_fixmap, fixrange_init

## Integration Points
Integrated by the memory-management stack. Page-table setup, TLB management, direct-map access, sanitizers, and huge-page code all depend on these definitions being internally consistent.

## Risks
Address-translation mistakes are high impact here. Wrong PFN math, ASID handling, or fixmap boundaries can destabilize boot, corrupt memory, or create hard-to-reproduce TLB bugs.

## Test/Build Signals
Build coverage depends on configuration such as CONFIG_HIGHMEM. The practical signal is that LoongArch kernels compile cleanly with those options on and the related runtime path executes without architecture-specific warnings.
