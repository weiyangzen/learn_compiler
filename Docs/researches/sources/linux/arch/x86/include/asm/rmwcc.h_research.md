# Research: sources/linux/arch/x86/include/asm/rmwcc.h

## Purpose
Provides a declaration-heavy architecture header for architecture-specific x86 declarations. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Notable macros/constants: `_ASM_X86_RMWcc`, `__CLOBBERS_MEM`, `__GEN_RMWcc`, `GEN_UNARY_RMWcc_4`, `GEN_UNARY_RMWcc_3`, `GEN_UNARY_RMWcc`, `GEN_BINARY_RMWcc_6`, `GEN_BINARY_RMWcc_5`, `GEN_BINARY_RMWcc`, `GEN_UNARY_SUFFIXED_RMWcc`, `GEN_BINARY_SUFFIXED_RMWcc`

## Control Flow
Macro definitions such as `_ASM_X86_RMWcc`, `__CLOBBERS_MEM`, `__GEN_RMWcc`, `GEN_UNARY_RMWcc_4` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: `linux/args.h`

## Integration Points
- Integration is primarily through inclusion: other x86 headers and C files depend on these constants/types to stay ABI-compatible.

## Risks
- This header carries many compile-time knobs, so small macro edits can produce broad behavioral changes without a single obvious call site.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere rmwcc.h is included.
