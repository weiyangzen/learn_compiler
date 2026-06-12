# Research: sources/linux/drivers/watchdog/octeon-wdt-main.c

## Purpose
This file implements the Cavium/Marvell OCTEON watchdog driver. It manages a per-CPU hardware watchdog, uses software countdowns to provide longer user-requested heartbeats, installs per-CPU IRQ handlers and an NMI register-dump path, and registers a watchdog-core device.

## Important APIs/data structures
Global state includes hardware divisor, timeout count, max period, software countdown values, `irq_enabled_cpus`, and the boot vector used for NMI stage two. `octeon_wdt_ops` provides start, stop, ping, and set-timeout. `octeon_wdt_nmi_stage3()` is the C endpoint for the assembly NMI handler and prints saved registers plus CIU state. CPU hotplug callbacks are installed with `cpuhp_setup_state()`.

## Control flow
Init obtains the OCTEON boot vector, selects a hardware divisor by model, computes the largest hardware period that fits the 16-bit watchdog length, calculates software countdown parameters for the heartbeat, registers the watchdog device, and installs CPU hotplug state unless disabled. Each CPU online callback points the boot vector at `octeon_wdt_nmi_stage2`, disables old watchdog state, creates or selects the watchdog IRQ, requests it, sets affinity, pokes the watchdog, and enables interrupt+NMI+soft-reset mode. IRQ handling either pokes and decrements software countdown or disables the IRQ to let the watchdog progress to NMI/reset. Userspace ping pokes all online CPUs, resets countdowns, and reenables disabled watchdog IRQs. Cleanup unregisters the watchdog, removes CPU hotplug state, and disables boot-bus NMI memory.

## Dependencies
The driver is deeply tied to MIPS OCTEON headers, CVMX CSR accessors, CPU hotplug, IRQ domains, per-CPU CPU mapping, watchdog core, and `prom_putchar()` for emergency serial output. It depends on `octeon-wdt-nmi.S` for the second-stage NMI handler.

## Integration points
It integrates with watchdog core as a single logical device while programming per-CPU hardware watchdogs. CPU hotplug integration keeps watchdogs aligned with online CPUs. The NMI boot-vector path connects low-level OCTEON exception handling to the C register dump.

## Risks
This is architecture-specific and sensitive to OCTEON model differences, divisor calculations, CIU/CIU2/CIU3 interrupt layout, and boot-vector memory lifetime. Software countdowns intentionally allow earlier reset if interrupts stop running. The NMI dump path uses polling serial output and deliberate delays, which is appropriate for emergency reset but not normal contexts.

## Test/build signals
Build signals include OCTEON architecture headers, CVMX symbols, and the assembly symbol `octeon_wdt_nmi_stage2`. Runtime signals include successful watchdog registration, CPU hotplug watchdog enablement on each CPU, watchdog IRQs firing and poking, user pings resetting all per-CPU countdowns, and NMI dumps followed by chip reset during fault testing.
