# Research: sources/linux/arch/x86/include/asm/hyperv_timer.h

## Purpose
Provides the minimal x86 Hyper-V raw-timer accessor by aliasing it to `rdtsc_ordered()`.

## Important APIs/Data Structures
- Important macros/constants: `_ASM_X86_HYPERV_TIMER_H`, `hv_get_raw_timer`

## Control Flow
No separate control flow: callers expand `hv_get_raw_timer()` directly to an ordered TSC read.

## Dependencies
- Direct includes: `<asm/msr.h>`.
- Build signal from the file itself: approximately 9 lines of declarations/macros, which indicates this header is mostly declarative.

## Integration Points
Used by Hyper-V timer or clock paths that want a raw counter read without dragging in a larger timer API.

## Risks
Tiny surface; correctness is inherited from the chosen TSC accessor and Hyper-V’s assumptions about it.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
