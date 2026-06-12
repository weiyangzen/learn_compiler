# Research: sources/linux/arch/sparc/kernel/sun4d_smp.c

## Purpose
This file provides Sun4d-specific SMP backend logic for 32-bit SPARC. It manages processor bring-up handshakes, board LED/status signaling, Sun4d IPI generation and decoding, cross-call serialization, per-CPU timer interrupts, and trap-table adjustments needed for this machine family.

## Important APIs/data structures
- State: `smp_processors_ready`, `smp_highest_cpu`, `cpu_leds[]`.
- Per-CPU IPI work queue: `struct sun4d_ipi_work { single, msk, resched; }`.
- Cross-call transport: `struct smp_funcall ccall_info`, `cross_call_lock`.
- Boot hooks: `sun4d_cpu_pre_starting()`, `sun4d_cpu_pre_online()`, `smp4d_boot_cpus()`, `smp4d_boot_one_cpu()`, `smp4d_smp_done()`.
- IPI support: `smp4d_ipi_init()`, `sun4d_ipi_interrupt()`, `sun4d_send_ipi()`, `sun4d_ipi_single()`, `sun4d_ipi_mask_one()`, `sun4d_ipi_resched()`.
- Cross-call runtime: `sun4d_cross_call()`, `smp4d_cross_call_irq()`.
- Timer path: `smp4d_percpu_timer_interrupt()`.
- Backend registration: `sun4d_init_smp()`.

## Control flow
- Boot-time init zeroes per-CPU IPI work and caches the boot CPU state in `smp4d_boot_cpus()`.
- When a secondary CPU starts, `sun4d_cpu_pre_starting()` updates front-panel LEDs and enables only selected interrupt levels. `sun4d_cpu_pre_online()` flips the `cpu_callin_map` handshake bit, waits for `current_set[]` and CPU-ID state to be valid, installs `%g6`, attaches `init_mm`, waits for `smp_commenced_mask`, then enables PIL 14.
- `smp4d_boot_one_cpu()` programs the context table cookie and asks PROM to launch `sun4d_cpu_startup`, polling for `cpu_callin_map[i]`.
- IPI senders set one of the per-CPU work flags then emit a hardware IPI via `cc_set_igen()`. The interrupt-side handler consumes those flags and invokes the generic reschedule or call-function paths.
- Cross calls serialize through `cross_call_lock`, publish the target function and arguments into `ccall_info`, send IPIs to the target mask, and spin until all CPUs mark entry and exit completion.
- `smp4d_smp_done()` finalizes online CPU ring ordering, marks processors ready, and asks `sun4d_distribute_irqs()` to rebalance SBUS interrupt targets.

## Dependencies
- The common 32-bit SMP layer in `smp_32.c`.
- Sun4d hardware helpers for IPI generation, LED control, interrupt-mask control, and profile IRQ programming.
- Trap table globals from the broader SPARC trap code (`t_nmi`, `linux_trap_ipi15_*`).

## Integration points
- Registers its `sparc32_ipi_ops` implementation so `smp_32.c` can route generic SMP signals to Sun4d hardware.
- Works with `sun4d_irq.c` for IRQ distribution, timer programming, and IPI IRQ dispatch.
- Uses `clock_event_device` instances prepared by `time_32.c`.

## Risks
- Uses busy-wait synchronization and direct shared-memory polling for bring-up and cross-call completion, so lost IPIs or invalid `current_set[]` state can deadlock boot.
- Trap table patching is hard-coded and architecture-specific; an offset mistake would break IPI15 handling.
- LED and interrupt-mask sequencing is part of CPU-start correctness, not just cosmetics.

## Test/build signals
- Runtime success signals include secondary CPUs setting `cpu_callin_map`, LEDs changing state, and `smp4d_cross_call_irq()` delivering functions correctly.
- Build signals depend on Sun4d-only headers and `CONFIG_SMP`.
- Timer IRQ activity on non-boot CPUs and successful irq redistribution are key integration validations.
