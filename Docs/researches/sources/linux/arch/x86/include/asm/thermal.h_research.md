# Research: sources/linux/arch/x86/include/asm/thermal.h

## Purpose
Provides a thin wrapper/ABI header for architecture-specific x86 declarations. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Functions/helpers surfaced here: `therm_lvt_init`, `intel_init_thermal`, `x86_thermal_enabled`, `intel_thermal_interrupt`
- Notable macros/constants: `_ASM_X86_THERMAL_H`

## Control Flow
The header exposes entry points such as `therm_lvt_init`, `intel_init_thermal`, `x86_thermal_enabled`, `intel_thermal_interrupt` that other x86 code calls as part of its runtime path. Inline helpers like `therm_lvt_init`, `intel_init_thermal` encode the fast path directly in callers, so control flow is partly compiled into each include site rather than funneled through one C file. Macro definitions such as `_ASM_X86_THERMAL_H` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: none directly; this header stands mostly on built-in preprocessor/types context.

## Integration Points
- Acts as the call boundary for implementation units that provide `therm_lvt_init`, `intel_init_thermal`, `x86_thermal_enabled`, `intel_thermal_interrupt`.

## Risks
- Inline helper changes alter code generation in every translation unit that includes the header, which can complicate review and bisecting.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere thermal.h is included.
- Link/build signal: providers and callers of `therm_lvt_init`, `intel_init_thermal`, `x86_thermal_enabled`, `intel_thermal_interrupt` must still agree on prototypes and calling convention.
