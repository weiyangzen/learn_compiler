# Research: sources/linux/arch/powerpc/include/asm/vmalloc.h

## Purpose
Defines PowerPC capabilities for huge-page-backed `vmap` layers by exposing whether PUD- and PMD-sized mappings are supported in the active MMU mode.

## Important APIs/Data Structures
- Key macros: _ASM_POWERPC_VMALLOC_H, arch_vmap_pud_supported, arch_vmap_pmd_supported
- Exported declarations: return radix_enabled();; return radix_enabled();

## Control Flow
This is a declarative header rather than an executing translation unit. Control flow is realized in downstream code that includes it: compile-time guards select the relevant ABI or architecture branch, and the resulting macros, inline helpers, or structure layouts steer runtime behavior elsewhere.

## Dependencies
- Includes: #include <asm/mmu.h>, #include <asm/page.h>
- Notable compile-time symbols: _ASM_POWERPC_VMALLOC_H, arch_vmap_pud_supported, arch_vmap_pmd_supported

## Integration Points
Included by PowerPC kernel code that needs this architecture-specific interface. Direct includes: #include <asm/mmu.h>, #include <asm/page.h>

## Risks
Because this file defines architecture-local constants or inline behavior, small mistakes can be amplified across many call sites. Conditional compilation is a recurring risk because inactive branches may not be exercised often.

## Test/Build Signals
Build signals come from compiling PowerPC objects that include this header. Runtime signals depend on the subsystems using the exported helpers or constants, especially on configuration branches represented in the file.
