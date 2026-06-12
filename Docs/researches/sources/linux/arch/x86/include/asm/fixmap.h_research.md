# Research: sources/linux/arch/x86/include/asm/fixmap.h

## Purpose
Declares the compile-time fixed virtual-address slots used for early boot mappings, APIC windows, temporary kmap slots, and other architecture-defined permanent or boot-time mappings.

## Important APIs/Data Structures
- Exported or inline routines: `reserve_top_address`, `__native_set_fixmap`
- Key data structures: enums `fixed_addresses`.
- Important macros/constants: `_ASM_X86_FIXMAP_H`, `FIXMAP_PMD_TOP`, `FIXADDR_TOP`, `FIXADDR_TOP`, `NR_FIX_BTMAPS`, `FIX_BTMAPS_SLOTS`, `TOTAL_FIX_BTMAPS`, `FIXADDR_SIZE`, `FIXADDR_START`, `FIXADDR_TOT_SIZE`, `FIXADDR_TOT_START`, `FIXMAP_PAGE_NOCACHE` (plus 2 more in the file)

## Control Flow
Boot code reserves top address space, chooses `FIXADDR_TOP`, enumerates permanent slots, then uses `native_set_fixmap()` or early helpers to bind physical pages to those fixed virtual addresses.

## Dependencies
- Direct includes: `<asm/kmap_size.h>`, `<linux/kernel.h>`, `<asm/apicdef.h>`, `<asm/page.h>`, `<asm/pgtable_types.h>`, `<linux/threads.h>`, `<uapi/asm/vsyscall.h>`, `<asm-generic/fixmap.h>`.
- Build signal from the file itself: approximately 200 lines of declarations/macros, which indicates this header is a non-trivial architecture contract.

## Integration Points
Sits underneath early ioremap, local APIC and IO-APIC setup, kmap-local temporary mappings, APEI/TXT special mappings, and generic fixmap helpers from `asm-generic/fixmap.h`.

## Risks
The enum order and derived size macros define virtual-address layout. Inserting or mis-sizing entries can break early page tables, overlap vmalloc space, or invalidate assembly assumptions about the fixmap window.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
