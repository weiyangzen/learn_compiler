# Research: sources/linux/arch/arm/include/asm/arch_timer.h

## Purpose
Defines ARM32 architectural timer register accessors and feature helpers for CP15-backed physical and virtual timers.

## Important APIs/data structures
- `arch_timer_arch_init()`: external architecture init hook.
- `arch_timer_reg_write_cp15()` / `arch_timer_reg_read_cp15()`: inline accessors for timer control and compare-value registers.
- Counter readers: `arch_timer_get_cntfrq()`, `__arch_counter_get_cntpct()`, `__arch_counter_get_cntvct()` and stable aliases.
- Kernel control helpers: `arch_timer_get_cntkctl()`, `arch_timer_set_cntkctl()`, `arch_timer_set_evtstrm_feature()`, `arch_timer_have_evtstrm_feature()`.
- Compatibility macros `has_erratum_handler()` and `erratum_handler()`.

## Control flow
The read/write accessors branch on physical vs virtual timer access mode and on the requested register enum, emitting the corresponding CP15 instructions or `BUILD_BUG()` for unsupported combinations. Counter readers issue an `isb()` before `mrrc` to guarantee ordering. Event-stream helpers simply set or test the `HWCAP_EVTSTRM` bit in `elf_hwcap`.

## Dependencies
Depends on barrier primitives, HWCAP definitions, generic clocksource types, `clocksource/arm_arch_timer.h`, and CP15 availability under `CONFIG_ARM_ARCH_TIMER`.

## Integration points
Serves as the ARM32 backend for the generic ARM architectural timer framework and any in-kernel code that needs direct access to CNTFRQ, CNTPCT, CNTVCT, or timer control registers.

## Risks
Only a subset of timer registers are exposed here; unsupported enum values intentionally hard-fail at build time. The file explicitly states that 32-bit ARM does not model timer errata, so higher layers cannot rely on arm64-style erratum dispatch.

## Test/build signals
Build is gated by `CONFIG_ARM_ARCH_TIMER`. Runtime signals are successful timer initialization and correct counter/control access on platforms that expose the architectural timer through CP15.
