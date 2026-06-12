# Research: sources/linux/drivers/irqchip/irq-aclint-sswi.c

## Purpose
This file implements ACLINT SSWI software interrupt support, providing inter-processor interrupts through memory-mapped set/clear words for RISC-V-style platforms and special T-Head C900 handling.

## Important APIs/data structures
Important state includes `sswi_ipi_virq` and per-CPU `sswi_cpu_regs`. Important functions are `aclint_sswi_ipi_send()`, `aclint_sswi_ipi_clear()`, `aclint_sswi_ipi_handle()`, `aclint_sswi_starting_cpu()`, `aclint_sswi_dying_cpu()`, `aclint_sswi_parse_irq()`, `aclint_sswi_probe()`, `generic_aclint_sswi_probe()`, and `thead_aclint_sswi_probe()`.

## Control flow
Early IRQCHIP_DECLARE probe maps the SSWI region, parses the parent IRQ, assigns per-CPU MMIO addresses, requests a per-CPU/chained IPI interrupt, and registers SMP IPI send/clear hooks. Sending an IPI writes to the target CPU's SSWI register. The handler clears the local pending bit and dispatches `ipi_mux_process()`. CPU hotplug startup enables the per-CPU IRQ and dying disables it.

## Dependencies
The driver uses CPU hotplug, interrupt/chained IRQ helpers, OF address parsing, spinlocks, SMP IPI infrastructure, string choice formatting, SBI/vendor ID helpers, and RISC-V/T-Head CSR constants.

## Integration points
Device-tree compatibles include generic MIPS/Nuclei ACLINT SSWI and T-Head C900 ACLINT SSWI. The file integrates with Linux SMP IPI routing rather than ordinary peripheral IRQ consumers.

## Risks
Per-CPU register address calculation and CPU hotplug enable/disable order are critical. The T-Head path depends on vendor-specific CSR state. Missing clear operations can cause repeated IPIs; incorrect mapping can send IPIs to the wrong hart.

## Test/build signals
Build is controlled by `CONFIG_ACLINT_SSWI` and optionally T-Head support. Runtime signals include successful early probe, working `smp_call_function`/reschedule IPIs, CPU hotplug IPI enablement, and no stuck software interrupts.
