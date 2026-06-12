# Research: sources/linux/arch/sparc/include/asm/timer_32.h

## Purpose
SPARC32 timer and clockevent definitions centered on the traditional counter-timer block.

## Important APIs/Data Structures
- Key macros/constants: `SBUS_CLOCK_RATE`, `TIMER_VALUE_SHIFT`, `TIMER_VALUE_MASK`, `TIMER_LIMIT_BIT`.
- Exported or inline entry points: `timer_interrupt`, `DECLARE_PER_CPU`, `register_percpu_ce`.
- Important data structures/types: `clock_event_device`.

## Control Flow
Timer control flows through either per-CPU clockevent registration or function-pointer based tick operations. Callers program compare registers or read counters through the abstractions here, while interrupt handlers use the same definitions to acknowledge and rearm the next event.

## Dependencies
- Direct includes: `<linux/clocksource.h>`, `<linux/irqreturn.h>`, `<asm-generic/percpu.h>`, `<asm/cpu_type.h>  /* For SUN4M_NCPUS */`.
- Generic-header reuse is part of the contract, so behavior is inherited rather than fully local.
- Several symbols are declarations only, so link-time satisfaction from other SPARC objects is required.

## Integration Points
It integrates SPARC32 timer hardware with the Linux clocksource and clockevent layers.

## Risks
- Most symbols here are low-level ABI or MM contracts, so even small field or bit changes can silently break assembly code or generic helpers that assume exact layouts.
- The header is macro-heavy, which increases the chance of type surprises, double evaluation, or include-order coupling if callers are not disciplined.
- There is explicit 32-bit versus 64-bit split behavior here, so parity bugs across the two variants are a realistic maintenance risk.

## Test/Build Signals
This is a SPARC32 header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it. Because it leans on `asm-generic` infrastructure, generic subsystem compile coverage is part of its effective test surface. Per-CPU declarations mean SMP-enabled builds are the most meaningful configuration signal for this file.
