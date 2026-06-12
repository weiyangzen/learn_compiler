# Research: sources/linux/arch/x86/include/asm/syscalls.h

## Purpose
Provides a thin wrapper/ABI header for system-call ABI glue. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Functions/helpers surfaced here: `ksys_ioperm`
- Notable macros/constants: `_ASM_X86_SYSCALLS_H`

## Control Flow
The header exposes entry points such as `ksys_ioperm` that other x86 code calls as part of its runtime path. Macro definitions such as `_ASM_X86_SYSCALLS_H` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: none directly; this header stands mostly on built-in preprocessor/types context.

## Integration Points
- Acts as the call boundary for implementation units that provide `ksys_ioperm`.

## Risks
- Risk is mostly contractual: even small declaration changes can break downstream users that are not visible in this file alone.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere syscalls.h is included.
- Link/build signal: providers and callers of `ksys_ioperm` must still agree on prototypes and calling convention.
