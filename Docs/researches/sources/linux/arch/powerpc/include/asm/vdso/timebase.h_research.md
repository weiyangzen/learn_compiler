# Research: sources/linux/arch/powerpc/include/asm/vdso/timebase.h

## Purpose
Provides inline accessors for the PowerPC timebase registers so VDSO and low-level code can read or write the architectural time counter without a syscall.

## Important APIs/Data Structures
- Key macros: _ASM_POWERPC_VDSO_TIMEBASE_H, mftb(), mftb(), mftb(), mftbu(), mftbu(), mttbl(v), mttbu(v)
- Exported declarations: return mftb();; mtspr(SPRN_TBWL, 0);; mtspr(SPRN_TBWU, upper);; mtspr(SPRN_TBWL, lower);

## Control Flow
This is a declarative header rather than an executing translation unit. Control flow is realized in downstream code that includes it: compile-time guards select the relevant ABI or architecture branch, and the resulting macros, inline helpers, or structure layouts steer runtime behavior elsewhere.

## Dependencies
- Includes: #include <asm/reg.h>
- Notable compile-time symbols: _ASM_POWERPC_VDSO_TIMEBASE_H, mftb(), mftb(), mftb(), mftbu(), mftbu(), mttbl(v), mttbu(v)

## Integration Points
Included by PowerPC kernel code that needs this architecture-specific interface. Direct includes: #include <asm/reg.h>

## Risks
Because this file defines architecture-local constants or inline behavior, small mistakes can be amplified across many call sites. Conditional compilation is a recurring risk because inactive branches may not be exercised often.

## Test/Build Signals
Build signals come from compiling PowerPC objects that include this header. Runtime signals depend on the subsystems using the exported helpers or constants, especially on configuration branches represented in the file.
