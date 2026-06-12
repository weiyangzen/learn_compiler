# Research: sources/linux/arch/powerpc/include/asm/vdso/gettimeofday.h

## Purpose
Supplies the PowerPC VDSO time/gettimeofday helper layer, including syscall fallbacks and architecture-specific clocksource access for user-visible time queries.

## Important APIs/Data Structures
- Key macros: _ASM_POWERPC_VDSO_GETTIMEOFDAY_H, VDSO_HAS_CLOCK_GETRES, VDSO_HAS_TIME, VDSO_DELTA_NOMASK, BUILD_VDSO32, vdso_clocksource_ok, vdso_shift_ns
- Exported declarations: register int ret asm ("r3");; return do_syscall_2(__NR_gettimeofday, (unsigned long)_tv, (unsigned long)_tz);; return do_syscall_2(__NR_clock_gettime, _clkid, (unsigned long)_ts);; return do_syscall_2(__NR_clock_getres, _clkid, (unsigned long)_ts);; return do_syscall_2(__NR_clock_gettime64, _clkid, (unsigned long)_ts);; return do_syscall_2(__NR_clock_getres_time64, _clkid, (unsigned long)_ts);; return do_syscall_2(__NR_clock_gettime, _clkid, (unsigned long)_ts);; return do_syscall_2(__NR_clock_getres, _clkid, (unsigned long)_ts);

## Control Flow
This is a declarative header rather than an executing translation unit. Control flow is realized in downstream code that includes it: compile-time guards select the relevant ABI or architecture branch, and the resulting macros, inline helpers, or structure layouts steer runtime behavior elsewhere.

## Dependencies
- Includes: #include <asm/vdso/timebase.h>, #include <asm/barrier.h>, #include <asm/unistd.h>, #include <uapi/linux/time.h>, #include <vdso/time32.h>
- Notable compile-time symbols: _ASM_POWERPC_VDSO_GETTIMEOFDAY_H, VDSO_HAS_CLOCK_GETRES, VDSO_HAS_TIME, VDSO_DELTA_NOMASK, BUILD_VDSO32, vdso_clocksource_ok, vdso_shift_ns

## Integration Points
Included by PowerPC kernel code that needs this architecture-specific interface. Direct includes: #include <asm/vdso/timebase.h>, #include <asm/barrier.h>, #include <asm/unistd.h>, #include <uapi/linux/time.h>, #include <vdso/time32.h>

## Risks
Because this file defines architecture-local constants or inline behavior, small mistakes can be amplified across many call sites. Conditional compilation is a recurring risk because inactive branches may not be exercised often.

## Test/Build Signals
Build signals come from compiling PowerPC objects that include this header. Runtime signals depend on the subsystems using the exported helpers or constants, especially on configuration branches represented in the file.
