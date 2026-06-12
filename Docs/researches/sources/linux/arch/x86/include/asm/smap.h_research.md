# Research: sources/linux/arch/x86/include/asm/smap.h

## Purpose
Provides a declaration-heavy architecture header for low-level CPU instruction wrappers. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Functions/helpers surfaced here: `clac`, `stac`, `lass_clac`, `lass_stac`, `smap_save`, `smap_restore`
- Notable macros/constants: `_ASM_X86_SMAP_H`, `ASM_CLAC`, `ASM_STAC`, `ASM_CLAC_UNSAFE`, `ASM_STAC_UNSAFE`

## Control Flow
Inline helpers like `clac`, `stac`, `lass_clac`, `lass_stac`, `smap_save` encode the fast path directly in callers, so control flow is partly compiled into each include site rather than funneled through one C file. Macro definitions such as `_ASM_X86_SMAP_H`, `ASM_CLAC`, `ASM_STAC`, `ASM_CLAC_UNSAFE` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: `asm/nops.h`, `asm/cpufeatures.h`, `asm/alternative.h`

## Integration Points
- Integration is primarily through inclusion: other x86 headers and C files depend on these constants/types to stay ABI-compatible.

## Risks
- Inline helper changes alter code generation in every translation unit that includes the header, which can complicate review and bisecting.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere smap.h is included.
