# Research: sources/linux/arch/arm/include/asm/memory.h

## Purpose
Note: this file should not be included explicitly, include <asm/page.h> to get access to these definitions.

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `setup_vectors_base`, `fixup_pv_table`, `__virt_to_phys_nodebug`, `__phys_addr_symbol`, `virt_to_phys`, `arm_has_idmap_alias`.
- There are no major C structure definitions in this header; the main API surface is encoded in constants and macros.
- Notable macros or constants include `__ASM_ARM_MEMORY_H`, `PAGE_OFFSET`, `KERNEL_OFFSET`, `TASK_SIZE`, `TASK_UNMAPPED_BASE`, `TASK_SIZE_26`, `MODULES_VADDR`, `MODULES_END`, and 33 more.
- Extern symbols referenced or declared here include `vectors_base`, `kernel_sec_start`, `kernel_sec_end`, `__pv_phys_pfn_offset`, `__pv_offset`, `__pv_table_end`, and 5 more.

## Control Flow
- Compile-time control flow is heavily shaped by `CONFIG_NEED_MACH_MEMORY_H`, `CONFIG_PAGE_OFFSET`, `CONFIG_MMU`, `CONFIG_KASAN`, `CONFIG_THUMB2_KERNEL`, `CONFIG_HIGHMEM`, and 9 more, which means different ARM build profiles see different declarations, stubs, or inline paths.
- Runtime behavior is thin in the header itself: helpers such as `setup_vectors_base`, `fixup_pv_table`, `__virt_to_phys_nodebug`, `__phys_addr_symbol`, and 2 more mostly compute simple values inline or forward work to out-of-line implementations.

## Dependencies
- Direct includes are `linux/compiler.h`, `linux/const.h`, `linux/types.h`, `linux/sizes.h`, `mach/memory.h`, `asm/kasan_def.h`.
- Build-time dependencies are dominated by ARM feature flags such as `CONFIG_NEED_MACH_MEMORY_H`, `CONFIG_PAGE_OFFSET`, `CONFIG_MMU`, `CONFIG_KASAN`, `CONFIG_THUMB2_KERNEL`, `CONFIG_HIGHMEM`, and 9 more.

## Integration Points
- Integration sits in the ARM memory-management pipeline, from early page-table construction through runtime mapping, fault, and cache-maintenance paths.
- Key integration hooks visible in this file are `vectors_base`, `kernel_sec_start`, `kernel_sec_end`, `__pv_phys_pfn_offset`, `__pv_offset`, `__pv_table_end`, `arch_phys_to_idmap_offset`, `setup_vectors_base`, and 6 more; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- Address-space interpretation is sensitive here; mixing physical, virtual, DMA, or MMIO addresses incorrectly would produce subtle breakage.
- The contract is tightly coupled to hardware-defined bit layouts, so stale constants or mismatched register programming can fail silently.
- Multiple `CONFIG_*` forks increase the chance of stale stubs, untested branches, or architecture-specific build regressions.

## Test/Build Signals
- Header guard `__ASM_ARM_MEMORY_H` is the first inclusion-sanity signal for the file.
- Compile-time or debug-oriented safety markers present here include `BUG`, `#error`.
- There are 15 distinct `CONFIG_*` references in the file, which makes multi-config build coverage more important than unit-style testing.
- The interface is split between C-only, assembler, or kernel-only consumers, so compile coverage needs to include each intended inclusion mode.
