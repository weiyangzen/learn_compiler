# Research: sources/linux/arch/powerpc/sysdev/mpic.c

## Purpose
Implements the PowerPC MPIC/OpenPIC interrupt controller stack, covering controller allocation, register mapping, IRQ-domain management, per-source mask/unmask/type/affinity logic, timer and IPI setup, chained-secondary MPICs, and suspend/resume preservation.

## Important APIs/Data Structures
Core entry points include `mpic_alloc()`, `mpic_assign_isu()`, `mpic_init()`, `mpic_get_irq()`, `mpic_get_coreint_irq()`, `mpic_get_mcirq()`, `mpic_set_affinity()`, `mpic_set_irq_type()`, `mpic_set_vector()`, `mpic_irq_set_priority()`, `mpic_setup_this_cpu()`, `mpic_teardown_this_cpu()`, `mpic_request_ipis()`, `smp_mpic_message_pass()`, and `mpic_reset_core()`. Key state includes the global MPIC list `mpics`, the primary controller pointer `mpic_primary`, register-bank abstractions, reserved vector arrays for timers/IPIs, optional HT fixup tables, protected-source bitmap, and per-controller `irq_chip` instances for normal IRQs, HT IRQs, IPIs, and timers.

## Control Flow
Setup begins with `mpic_alloc()`, which parses DT properties, selects access mode and feature flags, maps global/timer/CPU/ISU registers, computes vector reservations, optionally initializes Freescale error-interrupt support, creates the linear IRQ domain, and links the controller into the global list. `mpic_init()` then resets and programs hardware, initializes timer/IPI vector registers, optionally scans HT PICs and MSI workarounds, seeds every interrupt source with a masked vector/destination pair, sets the spurious vector, disables 8259 passthrough where possible, and installs chained handling for secondary MPICs. Runtime dispatch comes from `mpic_get_irq()` or `mpic_get_coreint_irq()`, which read the current vector, filter spurious/protected cases, and resolve Linux IRQs through the domain. Per-IRQ chip callbacks update vector/priority/destination registers directly, while SMP helpers request IPI mappings and dispatch per-message writes into CPU IPI registers. Power-management hooks snapshot and restore per-source vector/destination state.

## Dependencies
Depends on generic IRQ infrastructure, OF address/IRQ parsing, PowerPC MMIO or DCR access, SMP/IPI helpers, syscore registration, optional PCI MSI support, optional HyperTransport fixup support, and the companion declarations in `mpic.h`.

## Integration Points
This is the central interrupt controller implementation for many PowerPC platforms. It feeds `ppc_md.get_irq`, hosts Linux IRQ mappings for MPIC-backed devices, coordinates with `mpic_msi.c`, `mpic_u3msi.c`, `mpic_msgr.c`, and `mpic_timer.c`, and exposes SMP IPI services to the platform SMP layer.

## Risks
The file is large and flag-heavy, so behavior varies substantially by hardware generation and configuration. Several branches rely on exact DT properties or platform fixups, and register programming order matters for masking timeouts, HT errata workarounds, and Freescale-specific features. The code also documents one leak path if IRQ-domain allocation fails after mappings are created.

## Test/Build Signals
There are no unit tests; confidence comes from compiling across the many config combinations and from successful runtime initialization messages, IRQ delivery, SMP IPI operation, and suspend/resume state restoration on MPIC systems.
