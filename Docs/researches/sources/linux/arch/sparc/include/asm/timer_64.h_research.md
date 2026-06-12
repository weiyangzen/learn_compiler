# Research: sources/linux/arch/sparc/include/asm/timer_64.h

## Purpose
SPARC64 tick/stick timer abstraction built around per-platform function pointers.

## Important APIs/Data Structures
- Key macros/constants: `TICK_PRIV_BIT`, `TICKCMP_IRQ_BIT`, `HBIRD_STICKCMP_ADDR`, `HBIRD_STICK_ADDR`, `GET_TICK_NINSTR`.
- Exported or inline entry points: `long`, `int`, `void`, `sparc64_get_clock_tick`, `setup_sparc64_timer`.
- Important data structures/types: `sparc64_tick_ops`, `get_tick_patch`.

## Control Flow
Timer control flows through either per-CPU clockevent registration or function-pointer based tick operations. Callers program compare registers or read counters through the abstractions here, while interrupt handlers use the same definitions to acknowledge and rearm the next event.

## Dependencies
- Direct includes: `<uapi/asm/asi.h>`, `<linux/types.h>`, `<linux/init.h>`.
- UAPI coupling is explicit, so user-visible ABI drift matters.
- Several symbols are declarations only, so link-time satisfaction from other SPARC objects is required.

## Integration Points
It integrates multiple SPARC64 timer back ends behind one `tick_ops` function-table contract used by clocksource and interrupt code.

## Risks
- Most symbols here are low-level ABI or MM contracts, so even small field or bit changes can silently break assembly code or generic helpers that assume exact layouts.
- The header is macro-heavy, which increases the chance of type surprises, double evaluation, or include-order coupling if callers are not disciplined.
- Inline assembly and register constraints are a major portability/build risk; small syntax or register-name changes can break the header immediately.
- There is explicit 32-bit versus 64-bit split behavior here, so parity bugs across the two variants are a realistic maintenance risk.

## Test/Build Signals
This is a SPARC64 header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it. Any build or export step that checks UAPI compatibility is relevant because some definitions are shared with user space.
