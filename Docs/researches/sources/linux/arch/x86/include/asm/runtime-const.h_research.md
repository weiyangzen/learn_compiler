# Research: sources/linux/arch/x86/include/asm/runtime-const.h

## Purpose
Provides a thin wrapper/ABI header for timekeeping hooks. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Functions/helpers surfaced here: `__runtime_fixup_ptr`, `__runtime_fixup_shift`, `runtime_const_fixup`
- Notable macros/constants: `_ASM_RUNTIME_CONST_H`, `runtime_const_ptr`, `runtime_const_shift_right_32`, `runtime_const_init`

## Control Flow
Inline helpers like `__runtime_fixup_ptr`, `__runtime_fixup_shift`, `runtime_const_fixup` encode the fast path directly in callers, so control flow is partly compiled into each include site rather than funneled through one C file. Macro definitions such as `_ASM_RUNTIME_CONST_H`, `runtime_const_ptr`, `runtime_const_shift_right_32`, `runtime_const_init` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: none directly; this header stands mostly on built-in preprocessor/types context.

## Integration Points
- Integration is primarily through inclusion: other x86 headers and C files depend on these constants/types to stay ABI-compatible.

## Risks
- Inline helper changes alter code generation in every translation unit that includes the header, which can complicate review and bisecting.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere runtime-const.h is included.
