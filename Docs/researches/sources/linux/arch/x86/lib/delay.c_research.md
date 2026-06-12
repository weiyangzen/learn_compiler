# Research: sources/linux/arch/x86/lib/delay.c

## Purpose
Implements x86 busy-wait delay primitives and selects among loop-based, TSC-based, and halt-assisted delay mechanisms depending on platform capabilities.

## Important APIs/Data Structures
- Core internal functions are `delay_loop()`, `delay_tsc()`, `delay_halt_tpause()`, `delay_halt_mwaitx()`, and `delay_halt()`.
- Global function pointers `delay_fn` and `delay_halt_fn` encode the currently selected mechanism.
- Public APIs include `use_tsc_delay()`, `use_tpause_delay()`, `use_mwaitx_delay()`, `read_current_timer()`, `__delay()`, `__const_udelay()`, `__udelay()`, and `__ndelay()`.

## Control Flow
- Boot-time selector functions swap `delay_fn` from the default alignment-sensitive loop to TSC or halt-assisted variants.
- `delay_tsc()` spins on `rdtsc_ordered()`, briefly reenabling preemption and compensating for CPU migration by rebasing the remaining cycles.
- Halt-assisted delays repeatedly call the vendor-specific halt primitive until elapsed TSC cycles satisfy the request.
- `__const_udelay()` converts time units into loop counts using `loops_per_jiffy`, then funnels into `__delay()`.

## Dependencies
- Includes scheduler, timex, preemption, delay, processor, timer, and mwait headers; SMP-specific helpers are included when configured.
- Depends on TSC, `TPAUSE`, `MWAITX`, and per-CPU calibration state.

## Integration Points
- Fundamental timing primitive for low-level kernel code on x86.
- Build policy in the Makefile disables some coverage/sanitizer instrumentation to avoid recursion and unstable timing.

## Risks
- Delay accuracy depends on calibration, CPU migration compensation, and vendor-specific halt semantics.
- Busy-wait loops can interfere with latency-sensitive contexts; halt-assisted paths may return early and rely on outer retry logic.
- Function-pointer selection happens during boot, so partial initialization bugs affect the whole architecture.

## Test/Build Signals
- Exported symbols are heavily used throughout the kernel.
- Build-time sanitizer exclusions and runtime timer calibration/latency behavior are the main signals.
