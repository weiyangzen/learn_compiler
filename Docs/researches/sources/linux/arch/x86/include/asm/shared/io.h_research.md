# Research: sources/linux/arch/x86/include/asm/shared/io.h

## Purpose
Provides a declaration-heavy architecture header for shared x86 low-level ABI definitions. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Functions/helpers surfaced here: `bwl`
- Notable macros/constants: `_ASM_X86_SHARED_IO_H`, `BUILDIO`, `inb`, `inw`, `inl`, `outb`, `outw`, `outl`

## Control Flow
Inline helpers like `bwl` encode the fast path directly in callers, so control flow is partly compiled into each include site rather than funneled through one C file. Macro definitions such as `_ASM_X86_SHARED_IO_H`, `BUILDIO`, `inb`, `inw` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: `linux/types.h`

## Integration Points
- Integration is primarily through inclusion: other x86 headers and C files depend on these constants/types to stay ABI-compatible.

## Risks
- Inline helper changes alter code generation in every translation unit that includes the header, which can complicate review and bisecting.
- The file participates in an ABI/shared contract, so compatibility matters more than local cleanliness.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere io.h is included.
