# Research: sources/linux/drivers/clocksource/timer-clint.c

## Purpose
- Implements the RISC-V CLINT block as both a 64-bit clocksource/sched_clock provider and a per-CPU one-shot timer source.
- Also wires the CLINT software-interrupt path into the Linux IPI mux for SMP systems.

## Important APIs and Data Structures
- Global pointers `clint_ipi_base`, `clint_timer_cmp`, and `clint_timer_val` define the MMIO layout; `clint_timer_freq`, `clint_timer_irq`, and `clint_ipi_irq` describe the active routing.
- `clint_clocksource` is a fixed 64-bit continuous clocksource; `clint_clock_event` is a per-CPU one-shot clockevent template.
- Important APIs are `request_percpu_irq()`, `ipi_mux_create()`, `irq_set_chained_handler()`, `cpuhp_setup_state()`, and `sched_clock_register()`.

## Control Flow
- `clint_timer_init_dt()` validates that the DT interrupts are actually `RV_IRQ_TIMER` and `RV_IRQ_SOFT`, maps the MMIO block, records the standard CLINT offsets, and registers the 64-bit clocksource plus sched_clock.
- It requests the percpu timer IRQ, creates the IPI mux and chained soft-interrupt handler on SMP systems, and then installs CPU hotplug callbacks that configure each CPU's clockevent device and enable the timer and IPI IRQs.
- Runtime timer delivery is simple: `clint_clock_next_event()` writes `mtimecmp` for the current hart, and `clint_timer_interrupt()` clears `IE_TIE` before dispatching the event handler.

## Dependencies
- Depends on RISC-V timebase globals, hart mapping helpers, CSR access, optional CLINT exports for M-mode, chained IRQ support, and IPI mux infrastructure.
- Uses 64-bit MMIO reads directly on 64-bit builds and a guarded hi/lo/hi sequence on 32-bit builds.

## Integration Points
- Bound through `TIMER_OF_DECLARE()` for both `riscv,clint0` and `sifive,clint0`.
- Integrates with the generic clocksource core, sched_clock, CPU hotplug, and SMP IPI delivery.
- Exposes `clint_clocksource` and a percpu `clint_clockevent`.

## Risks
- The driver assumes the CLINT IRQ descriptions are exact; mismatched interrupt specifiers cause an outright refusal to bind.
- Correct timer programming depends on `cpuid_to_hartid_map()` and `riscv_timebase`, both of which are external machine-level assumptions.
- IPI setup is tightly coupled to the muxed virtual-IPI model, so failures there leave timer support partially configured.

## Test/Build Signals
- Build-time signals are the two `TIMER_OF_DECLARE()` hooks and `CONFIG_SMP`/`CONFIG_64BIT` conditional paths.
- Runtime errors cover missing or invalid IRQs, MMIO mapping failure, clocksource registration failure, percpu IRQ setup failure, and IPI mux creation failure.
- Successful boot logs should print the CLINT timer frequency and CPU hotplug should enable both timer and IPI percpu IRQs.
