# Research: sources/linux/arch/sparc/include/asm/pcr.h

## Purpose
Performance-control register abstractions for SPARC CPUs, including PCR/PIC access hooks and overflow-related policy bits.

## Important APIs/Data Structures
- Key macros/constants: `PCR_PIC_PRIV`, `PCR_STRACE`, `PCR_UTRACE`, `PCR_N2_HTRACE`, `PCR_N2_TOE_OV0`, `PCR_N2_TOE_OV1`, `PCR_N2_MASK0`, `PCR_N2_MASK0_SHIFT`, and 20 more.
- Exported or inline entry points: `u64`, `void`, `deferred_pcr_work_irq`, `schedule_deferred_pcr_work`, `pcr_arch_init`.
- Important data structures/types: `pcr_ops`, `pt_regs`.

## Control Flow
Timer control flows through either per-CPU clockevent registration or function-pointer based tick operations. Callers program compare registers or read counters through the abstractions here, while interrupt handlers use the same definitions to acknowledge and rearm the next event.

## Dependencies
- Direct includes: none; callers must arrive with the right basic type and platform context already available.
- Several symbols are declarations only, so link-time satisfaction from other SPARC objects is required.

## Integration Points
This header connects perf/NMI code to CPU-specific counter back ends by abstracting PCR/PIC reads and writes behind function pointers.

## Risks
- Most symbols here are low-level ABI or MM contracts, so even small field or bit changes can silently break assembly code or generic helpers that assume exact layouts.
- The header is macro-heavy, which increases the chance of type surprises, double evaluation, or include-order coupling if callers are not disciplined.

## Test/Build Signals
This is a SPARC header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it.
