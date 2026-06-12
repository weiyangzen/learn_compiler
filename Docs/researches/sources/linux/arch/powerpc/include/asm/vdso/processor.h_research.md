# Research: sources/linux/arch/powerpc/include/asm/vdso/processor.h

## Purpose
Exposes lightweight PowerPC processor priority macros used inside VDSO code, abstracting hardware multithreading priority hints away from higher-level call sites.

## Important APIs/Data Structures
- Key macros: _ASM_POWERPC_VDSO_PROCESSOR_H, HMT_very_low(), HMT_low(), HMT_medium_low(), HMT_medium(), HMT_medium_high(), HMT_high(), HMT_very_low()

## Control Flow
This is a declarative header rather than an executing translation unit. Control flow is realized in downstream code that includes it: compile-time guards select the relevant ABI or architecture branch, and the resulting macros, inline helpers, or structure layouts steer runtime behavior elsewhere.

## Dependencies
- Includes: #include <asm/cputable.h>, #include <asm/feature-fixups.h>
- Notable compile-time symbols: _ASM_POWERPC_VDSO_PROCESSOR_H, HMT_very_low(), HMT_low(), HMT_medium_low(), HMT_medium(), HMT_medium_high(), HMT_high(), HMT_very_low(), HMT_low(), HMT_medium_low()

## Integration Points
Included by PowerPC kernel code that needs this architecture-specific interface. Direct includes: #include <asm/cputable.h>, #include <asm/feature-fixups.h>

## Risks
Because this file defines architecture-local constants or inline behavior, small mistakes can be amplified across many call sites. Conditional compilation is a recurring risk because inactive branches may not be exercised often.

## Test/Build Signals
Build signals come from compiling PowerPC objects that include this header. Runtime signals depend on the subsystems using the exported helpers or constants, especially on configuration branches represented in the file.
