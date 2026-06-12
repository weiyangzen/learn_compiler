# Research: sources/linux/arch/sparc/include/asm/vdso/gettimeofday.h

## Purpose
The SPARC VDSO fast-time implementation, including inline clock reads and syscall fallbacks.

## Important APIs/Data Structures
- Key macros/constants: `vdso_shift_ns`, `SYSCALL_STRING`, `SYSCALL_STRING`, `SYSCALL_CLOBBERS`, `__arch_get_vdso_u_time_data`.
- Exported or inline entry points: `__volatile__`, `asm`, `vread_tick_stick`, `vread_tick`.
- Important data structures/types: `vdso_time_data`, `__kernel_timespec`, `old_timespec32`, `__kernel_old_timeval`, `timezone`.

## Control Flow
User mode reaches these helpers directly from the VDSO. The fast path reads the current clock source (`tick`/`stick` style registers), consults VDSO data-page state, and only falls back to an actual syscall sequence when the clock mode or sequence validation says the fast path is unsafe.

## Dependencies
- Direct includes: `<uapi/linux/time.h>`, `<uapi/linux/unistd.h>`, `<vdso/align.h>`, `<vdso/clocksource.h>`, `<vdso/datapage.h>`, `<vdso/page.h>`, `<linux/types.h>`.
- UAPI coupling is explicit, so user-visible ABI drift matters.

## Integration Points
It is the arch-specific side of the generic VDSO timekeeping core, and also embeds fallback syscall sequences for user mode.

## Risks
- Most symbols here are low-level ABI or MM contracts, so even small field or bit changes can silently break assembly code or generic helpers that assume exact layouts.
- The header is macro-heavy, which increases the chance of type surprises, double evaluation, or include-order coupling if callers are not disciplined.
- Inline assembly and register constraints are a major portability/build risk; small syntax or register-name changes can break the header immediately.

## Test/Build Signals
This is a SPARC VDSO header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it. Any build or export step that checks UAPI compatibility is relevant because some definitions are shared with user space.
