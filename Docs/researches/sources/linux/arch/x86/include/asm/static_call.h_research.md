# Research: sources/linux/arch/x86/include/asm/static_call.h

## Purpose
Provides a declaration-heavy architecture header for runtime instruction patching. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Functions/helpers surfaced here: `__static_call_fixup`, `__static_call_update_early`
- Notable macros/constants: `_ASM_STATIC_CALL_H`, `__ARCH_DEFINE_STATIC_CALL_TRAMP`, `ARCH_DEFINE_STATIC_CALL_TRAMP`, `ARCH_DEFINE_STATIC_CALL_NULL_TRAMP`, `ARCH_DEFINE_STATIC_CALL_RET0_TRAMP`, `ARCH_ADD_TRAMP_KEY`, `static_call_update_early`

## Control Flow
The header exposes entry points such as `__static_call_fixup`, `__static_call_update_early`, `__static_call_fixup`, `__static_call_update_early` that other x86 code calls as part of its runtime path. Macro definitions such as `_ASM_STATIC_CALL_H`, `__ARCH_DEFINE_STATIC_CALL_TRAMP`, `ARCH_DEFINE_STATIC_CALL_TRAMP`, `ARCH_DEFINE_STATIC_CALL_NULL_TRAMP` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: `asm/text-patching.h`

## Integration Points
- Acts as the call boundary for implementation units that provide `__static_call_fixup`, `__static_call_update_early`, `__static_call_fixup`, `__static_call_update_early`.

## Risks
- Risk is mostly contractual: even small declaration changes can break downstream users that are not visible in this file alone.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere static_call.h is included.
- Link/build signal: providers and callers of `__static_call_fixup`, `__static_call_update_early`, `__static_call_fixup`, `__static_call_update_early` must still agree on prototypes and calling convention.
