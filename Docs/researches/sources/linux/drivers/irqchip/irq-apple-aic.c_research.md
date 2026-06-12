# Research: sources/linux/drivers/irqchip/irq-apple-aic.c

## Purpose
This file implements Apple Interrupt Controller support for Apple Silicon AIC, AIC2, and AIC3 variants. It handles normal IRQs, FIQ-backed pseudo interrupts, IPIs, affinity, and virtual GIC metadata for KVM.

## Important APIs/data structures
Important structures include `struct aic_info` and `struct aic_irq_chip`; important globals include `aic_irqc`, per-CPU `aic_fiq_unmasked`, and fast-IPI static keys. Core routines include `aic_handle_irq()`, `aic_handle_fiq()`, `aic_irq_mask()`, `aic_irq_unmask()`, `aic_irq_set_affinity()`, `aic_irq_domain_translate()`, `aic_irq_domain_alloc()`, `aic_ipi_send_fast()`, `aic_handle_ipi()`, `aic_init_smp()`, `aic_init_cpu()`, `build_fiq_affinity()`, and `aic_of_ic_init()`.

## Control flow
DT init chooses variant metadata, maps the controller, reads interrupt/die counts, initializes mask/config registers, creates an irqdomain, registers IRQ/FIQ handlers, sets up SMP IPI delivery, and publishes VGIC information. IRQ handling reads an event register, decodes die/type/number, and dispatches mapped Linux IRQs. FIQ handling services timers, PMU, and software IPIs through synthetic hwirqs. Domain allocation translates firmware interrupt specs into IRQ or FIQ hwirqs and installs the appropriate irq_chip.

## Dependencies
The driver uses bitfield helpers, cpuhotplug, MMIO, IRQCHIP/irqdomain APIs, jump labels, OF address parsing, ARM64 exception/sysreg helpers, Apple PMU definitions, virtualization helpers, and Apple AIC device-tree bindings.

## Integration points
It registers compatibles for `apple,aic`, `apple,aic2`, and `apple,t8122-aic3`. Integration points include Linux IRQ domains, arch IRQ/FIQ handlers, SMP IPI hooks, timer/PMU FIQ paths, CPU hotplug, and KVM VGIC info.

## Risks
AIC variants have different register layouts, die encoding, and target programming. Fast IPI system-register paths are CPU-feature-sensitive. FIQ masking is per-CPU and easy to desynchronize. Incorrect firmware-spec translation can mix IRQ and FIQ hwirqs.

## Test/build signals
Build is controlled by `CONFIG_APPLE_AIC`. Runtime signals include successful early DT probe, boot CPU and secondary CPU interrupt handling, timer/PMU FIQ delivery, SMP IPIs, affinity changes, and working virtualization metadata when KVM is enabled.
