# Research: sources/linux/arch/powerpc/include/asm/mpic.h

## Purpose
Defines the Message Passing Interrupt Controller register map, controller state structures, flags, and core management APIs for PowerPC systems using MPIC-compatible interrupt hardware. It covers standard MPIC, Tsi108 variants, primary/secondary controllers, MSI bitmap embedding, and optional U3/HT quirks.

## Important APIs/Data Structures
Important data structures are `struct mpic_irq_fixup`, `struct mpic_reg_bank`, `struct mpic_irq_save`, and especially `struct mpic`, which stores register banks, irq chips, topology, vectors, protected sources, MSI state, and PM save data. Important APIs include `mpic_alloc()`, `mpic_assign_isu()`, `mpic_init()`, `mpic_irq_set_priority()`, `mpic_setup_this_cpu()`, `mpic_teardown_this_cpu()`, `mpic_request_ipis()`, `smp_mpic_message_pass()`, `mpic_unmask_irq()`, `mpic_mask_irq()`, `mpic_end_irq()`, `mpic_get_one_irq()`, `mpic_get_irq()`, `mpic_get_coreint_irq()`, and `fsl_mpic_primary_get_version()`.

## Control Flow
The runtime flow is controller-lifecycle oriented: allocate an `mpic`, assign ISUs, initialize hardware, then use per-CPU setup/teardown and IRQ fetch/mask/EOI operations while the system runs. The file also encodes control flow through many flags that describe endianness, DCR access, vector width, CoreInt routing, reset policy, and hardware variants.

## Dependencies
Dependencies include generic IRQ infrastructure, DCR support, MSI bitmap management, OF device nodes, optional PM support, SMP/IPI support, and several config-gated quirk paths.

## Integration Points
This header integrates with platform interrupt bring-up, SMP IPIs, MSI allocation, irqdomain setup, suspend/resume, and low-level IRQ dispatch on a wide range of embedded and server PowerPC systems.

## Risks
Risk is high because register layout, hardware quirks, and endianness are all encoded here. The `struct mpic` layout is central to many drivers, and flag misconfiguration can completely change how the controller is accessed or initialized.

## Test/Build Signals
Build signals should cover standard MPIC, FSL MPIC, TSI108, MSI-enabled, SMP-enabled, and PM-enabled configurations. Runtime validation should include IRQ routing, IPI delivery, MSI allocation, and controller initialization on at least one big-endian and one quirk-heavy platform.
