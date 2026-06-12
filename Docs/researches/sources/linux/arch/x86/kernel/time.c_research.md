# Research: sources/linux/arch/x86/kernel/time.c

## Purpose
Provides the high-level x86 time-initialization hooks that connect legacy timer hardware, interrupt mode selection, TSC initialization, and VDSO clocksource sanity checks.

## Important APIs and Data Structures
- `time_init()` defers the real timer setup to the late init hook.
- `x86_late_time_init()` selects interrupt mode, initializes timers, and starts the TSC.
- `hpet_time_init()` prefers HPET and falls back to PIT.
- `clocksource_arch_init()` validates VDSO-eligible clocksource properties.
- `profile_pc()` exports the current instruction pointer for profiling callers.

## Control Flow
`time_init()` simply installs `x86_late_time_init()` as the deferred initializer because some timer setup needs working `ioremap`. Later, the late hook selects the interrupt mode, invokes the platform timer-init callback, initializes the final interrupt delivery mode, starts TSC support, and enables `TPAUSE`-based delay loops on supported CPUs. `hpet_time_init()` chooses HPET when available or PIT otherwise, then registers the legacy IRQ0 handler. `clocksource_arch_init()` disables VDSO exposure for a clocksource whose mask is not a full 64-bit counter.

## Dependencies
Depends on x86 platform callback tables (`x86_init`), HPET/PIT support, IRQ registration, TSC initialization, and VDSO clocksource metadata.

## Integration Points
Sits between generic timekeeping and x86 platform-specific timer selection. The clocksource validation directly affects what user space can access via the VDSO.

## Risks
Timer bring-up order matters: interrupt mode must be selected before PIT/HPET decisions, and TSC/VDSO assumptions must match the actual clocksource properties. Misconfiguration here can break timekeeping, interrupt delivery, or VDSO correctness.

## Test/Build Signals
Signals include working periodic timer interrupts, stable TSC-based timekeeping, and correct VDSO clocksource enablement or warnings. Build/runtime behavior varies with HPET, PIT, TSC, and WAITPKG support.
