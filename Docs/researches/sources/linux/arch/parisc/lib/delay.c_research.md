# Research: sources/linux/arch/parisc/lib/delay.c

## Purpose
Implements microsecond busy-wait delays on top of the per-CPU CR16 counter.

## Important APIs/Data Structures
- Functions: `__cr16_delay()`, `__udelay()`.

## Control Flow
The implementation is organized around __cr16_delay, __udelay. Callers enter through those helpers, which then dispatch through local switch/loop logic and architecture-specific kernel APIs rather than maintaining large local object state.

## Dependencies
- Direct header dependencies include `<linux/module.h>`, `<linux/preempt.h>`, `<linux/init.h>`, `<asm/delay.h>`, `<asm/special_insns.h>    /* for mfctl() */`, `<asm/processor.h> /* for boot_cpu_data */`.
- Also depends on nearby PARISC assembly/C code honoring the same register, frame, or symbol conventions.

## Integration Points
- Exports symbols to the wider kernel: `__udelay`.
- Integrates with neighboring PARISC files through direct symbol references and shared ABI/layout assumptions.

## Risks
- This code depends on exact PARISC register, memory-layout, or firmware assumptions rather than portable kernel defaults.

## Test/Build Signals
- Primary build signal is successful compilation and linkage into the PARISC kernel or vDSO image.
- No dedicated self-tests are defined inside this file; validation is mainly runtime behavior in the architecture paths it serves.
