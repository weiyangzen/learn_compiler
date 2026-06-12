# Research: sources/linux/arch/powerpc/include/asm/video.h

## Purpose
Adapts the generic framebuffer protection helpers to PowerPC page-protection rules for mmap-style video memory access.

## Important APIs/Data Structures
- Key macros: _ASM_VIDEO_H_, pgprot_framebuffer
- Exported declarations: return __phys_mem_access_prot(PHYS_PFN(offset), vm_end - vm_start, prot);

## Control Flow
This is a declarative header rather than an executing translation unit. Control flow is realized in downstream code that includes it: compile-time guards select the relevant ABI or architecture branch, and the resulting macros, inline helpers, or structure layouts steer runtime behavior elsewhere.

## Dependencies
- Includes: #include <asm/page.h>, #include <asm-generic/video.h>
- Notable compile-time symbols: _ASM_VIDEO_H_, pgprot_framebuffer

## Integration Points
Included by PowerPC kernel code that needs this architecture-specific interface. Direct includes: #include <asm/page.h>, #include <asm-generic/video.h>

## Risks
Because this file defines architecture-local constants or inline behavior, small mistakes can be amplified across many call sites. Conditional compilation is a recurring risk because inactive branches may not be exercised often.

## Test/Build Signals
Build signals come from compiling PowerPC objects that include this header. Runtime signals depend on the subsystems using the exported helpers or constants, especially on configuration branches represented in the file.
