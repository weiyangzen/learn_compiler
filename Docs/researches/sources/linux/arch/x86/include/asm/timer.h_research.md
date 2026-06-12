# Research: sources/linux/arch/x86/include/asm/timer.h

## Purpose
Provides a declaration-heavy architecture header for timekeeping hooks. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Key structures: `cyc2ns_data`
- Functions/helpers surfaced here: `native_sched_clock`, `recalibrate_cpu_khz`, `using_native_sched_clock`, `paravirt_set_sched_clock`, `cyc2ns_read_begin`, `cyc2ns_read_end`
- Notable macros/constants: `_ASM_X86_TIMER_H`
- External variables/state: `no_timer_check`

## Control Flow
The header exposes entry points such as `native_sched_clock`, `recalibrate_cpu_khz`, `using_native_sched_clock`, `paravirt_set_sched_clock`, `cyc2ns_read_begin` that other x86 code calls as part of its runtime path. Macro definitions such as `_ASM_X86_TIMER_H` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: `linux/pm.h`, `linux/percpu.h`, `linux/interrupt.h`, `linux/math64.h`
- Data/type definitions referenced directly: `cyc2ns_data`
- External state surfaced here: `no_timer_check`

## Integration Points
- Acts as the call boundary for implementation units that provide `native_sched_clock`, `recalibrate_cpu_khz`, `using_native_sched_clock`, `paravirt_set_sched_clock`.
- Shares global architecture state such as `no_timer_check` across boot, scheduler, MM, or trap-handling code.
- Its type layouts are consumed across subsystem boundaries; notable structures include `cyc2ns_data`.

## Risks
- Structure layout changes can silently break assembly, context-save code, firmware handoff, or user/kernel ABI expectations.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere timer.h is included.
- Link/build signal: providers and callers of `native_sched_clock`, `recalibrate_cpu_khz`, `using_native_sched_clock`, `paravirt_set_sched_clock` must still agree on prototypes and calling convention.
