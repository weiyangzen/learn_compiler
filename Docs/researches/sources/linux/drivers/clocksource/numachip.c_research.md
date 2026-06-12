# Research: sources/linux/drivers/clocksource/numachip.c

## Purpose
- Implements the Numachip2 local timer as an x86-specific clocksource and per-CPU one-shot clockevent device.
- Couples timer interrupts to the x86 platform IPI callback path instead of a DT or platform driver model.

## Important APIs and Data Structures
- `numachip2_clocksource` is a fixed 64-bit continuous clocksource with trivial `mult` and `shift`.
- `numachip2_clockevent` is a constant template copied into each CPU's `numachip2_ced` instance.
- Hardware access is through Numachip CSR helpers such as `numachip2_read64_lcsr()` and `numachip2_write64_lcsr()`.

## Control Flow
- `numachip_timer_init()` first checks that the machine is actually a Numachip2 system, resets the timer block, and registers the clocksource at `NSEC_PER_SEC`.
- It then installs `numachip_timer_interrupt()` as the platform IPI callback and schedules `numachip_timer_each()` on every CPU to program the per-CPU interrupt routing and register the copied clockevent device.
- `numachip2_set_next_event()` writes a deadline relative to `numachip2_timer()`, which is architecture-specific state external to this file.

## Dependencies
- Depends on x86/Numachip architecture headers, local APIC ID access, platform IPI callbacks, and the generic clocksource/clockevent core.
- Does not use DT, MMIO mapping, or a Linux driver model entrypoint beyond `arch_initcall()`.

## Integration Points
- Entered through `arch_initcall(numachip_timer_init)`.
- Integrates with x86 platform interrupt dispatch through `x86_platform_ipi_callback`.
- Registers one global clocksource and one per-CPU one-shot clockevent device.

## Risks
- The source frequency is fixed to `NSEC_PER_SEC`, so the code assumes the hardware timebase is already nanosecond-scaled.
- Tight coupling to x86 platform IPI plumbing means this code is not portable even across timer-capable non-Numachip x86 systems.
- Error handling is minimal after clocksource registration; per-CPU setup is expected to succeed on the target platform.

## Test/Build Signals
- Build-time signal is `arch_initcall()` and the architecture-specific include set.
- Functional activation is gated on `numachip_system == 2`, so absence on other hardware is expected behavior, not a failure.
- Successful operation should show clockevent registration on each CPU during `schedule_on_each_cpu()`.
