# Research: sources/linux/arch/sparc/kernel/sun4m_smp.c

## Purpose
This file is the Sun4m-specific SMP backend for 32-bit SPARC. It boots secondary CPUs using PROM, manages Sun4m software-interrupt IPIs, serializes cross-calls, and dispatches per-CPU timer interrupts through the Linux clockevents layer.

## Important APIs/data structures
- IPI levels: `IRQ_IPI_SINGLE`, `IRQ_IPI_MASK`, `IRQ_IPI_RESCHED`, `IRQ_CROSS_CALL`.
- Boot hooks: `sun4m_cpu_pre_starting()`, `sun4m_cpu_pre_online()`, `smp4m_boot_cpus()`, `smp4m_boot_one_cpu()`, `smp4m_smp_done()`.
- IPI helpers: `sun4m_send_ipi()`, `sun4m_ipi_resched()`, `sun4m_ipi_single()`, `sun4m_ipi_mask_one()`.
- Cross-call shared block: `struct smp_funcall ccall_info`.
- Runtime handlers: `sun4m_cross_call()`, `smp4m_cross_call_irq()`, `smp4m_percpu_timer_interrupt()`.
- Backend registration: `sun4m_init_smp()`.

## Control flow
- Secondary CPU online preparation sets `cpu_callin_map[cpuid]`, flushes cache/TLB, installs `%g6` from `current_set[]`, attaches `init_mm`, and spins until `smp_commenced_mask` allows it to proceed.
- `smp4m_boot_one_cpu()` computes the per-CPU trampoline entry from `sun4m_cpu_startup`, repopulates `smp_penguin_ctable`, invokes `prom_startcpu()`, and polls for the call-in handshake.
- `smp4m_smp_done()` creates a ring of online CPUs through `cpu_data(i).next`, which later supports IRQ rotation.
- IPI helpers write the proper software interrupt level into the target CPU’s interrupt register.
- `sun4m_cross_call()` serializes remote function execution, publishes function and arguments into `ccall_info`, sends cross-call IPIs to the target mask, and spins until each target CPU marks both entry and completion.
- `smp4m_percpu_timer_interrupt()` selects the CPU-local clockevent, acknowledges either periodic or oneshot profile/timer state, and runs the clockevent handler inside IRQ enter/exit wrappers.

## Dependencies
- Shared 32-bit SMP core in `smp_32.c`.
- Sun4m IRQ register mappings and timer helpers from `sun4m_irq.c`.
- PROM startup and MM context table state.

## Integration points
- Registers `sparc32_ipi_ops`, making this the hardware implementation behind generic scheduler and call-function IPIs on Sun4m.
- Uses `sparc32_clockevent` devices registered by the common time code.
- Depends on assembly trampoline labels defined in `trampoline_32.S`.

## Risks
- Cross calls rely on shared global state and polling, which is simple but deadlock-prone if a target CPU never reaches the handler.
- PROM startup is fragile; the boot code comment explicitly points to trampoline layout assumptions.
- The boot CPU ring in `cpu_data(i).next` is built only from currently online CPUs, so ordering bugs would affect later IRQ rotation policies.

## Test/build signals
- Runtime success means secondary CPUs call in, cross-call IPIs execute, and per-CPU timer interrupts drive registered clockevents.
- Build coupling is limited to Sun4m-specific interrupt/timer headers and `CONFIG_SMP`.
- Boot logs from `prom_startcpu()` and the final SMP online state are key verification outputs.
