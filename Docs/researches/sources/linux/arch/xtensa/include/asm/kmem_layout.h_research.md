# Research: sources/linux/arch/xtensa/include/asm/kmem_layout.h

## Purpose
Defines the Xtensa kernel virtual-memory layout, region boundaries, and related address macros.

## Important APIs/Data Structures
- Important macros/constants include `_XTENSA_KMEM_LAYOUT_H`, `XCHAL_PAGE_TABLE_VADDR`, `XCHAL_PAGE_TABLE_SIZE`, `XCHAL_KSEG_CACHED_VADDR`, `XCHAL_KSEG_BYPASS_VADDR`, `XCHAL_KSEG_SIZE`, `XCHAL_KSEG_ALIGNMENT`, `XCHAL_KSEG_TLB_WAY`.

## Control Flow
- The file is mostly declarative, so its effective control flow comes from the code or tooling that consumes these definitions.
- The implementation also relies on macro-style helpers such as `KERNEL_STACK_SIZE`, which indicates interaction with common low-level infrastructure.

## Dependencies
- Direct header dependencies: `asm/core.h`, `asm/types.h`.
- Compile-time dependencies are gated by configuration symbols including `CONFIG_MMU`, `CONFIG_XTENSA_KSEG_MMU_V2`, `CONFIG_XTENSA_KSEG_256M`, `CONFIG_XTENSA_KSEG_512M`, `CONFIG_KSEG_PADDR`, `CONFIG_USE_OF`, `CONFIG_KASAN`.

## Integration Points
- Architecture integration is visible through `asm/` headers, which bind this file to low-level ABI contracts such as page tables, traps, atomics, cache handling, or boot entry rules.

## Risks
- Memory-management and cache/TLB coordination are a risk area because stale translations or incomplete maintenance can produce subtle failures.
- Configuration mistakes can silently exclude required code paths or combine incompatible options, so some integration risk sits in selection logic rather than runtime code.

## Test/Build Signals
- Build success depends on the included headers resolving cleanly: `asm/core.h`, `asm/types.h`.
- Compile-time behavior is steered by local macros such as `_XTENSA_KMEM_LAYOUT_H`, `XCHAL_PAGE_TABLE_VADDR`, `XCHAL_PAGE_TABLE_SIZE`, `XCHAL_KSEG_CACHED_VADDR`, `XCHAL_KSEG_BYPASS_VADDR`.
- Configuration sensitivity is visible through `CONFIG_MMU`, `CONFIG_XTENSA_KSEG_MMU_V2`, `CONFIG_XTENSA_KSEG_256M`, `CONFIG_XTENSA_KSEG_512M`, `CONFIG_KSEG_PADDR`, `CONFIG_USE_OF`.
