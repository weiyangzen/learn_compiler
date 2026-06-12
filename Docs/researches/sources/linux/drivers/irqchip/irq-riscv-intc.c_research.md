# Research: sources/linux/drivers/irqchip/irq-riscv-intc.c

## Purpose
This file implements the RISC-V per-hart local interrupt controller domain for supervisor local interrupts, including AIA TOPI handling, Andes custom local interrupts, and ACPI RINTC metadata helpers.

## Important APIs/data structures
- `intc_domain` is the global local interrupt domain used by child irqchips.
- `riscv_intc_irq()` dispatches standard trap cause IDs; `riscv_intc_aia_irq()` drains `CSR_TOPI` under AIA.
- `riscv_intc_chip` and `andes_intc_chip` mask/unmask standard CSR IE bits or Andes SLIE bits.
- ACPI `struct rintc_data` caches RINTC hart, context, PLIC/APLIC ID, and IMSIC MMIO data.

## Control flow
DT init runs once per CPU interrupt-controller node but only creates the domain for the boot CPU's node; non-boot nodes are marked initialized for dependency resolution. Common init creates a tree domain, chooses AIA or non-AIA top-level handler, and publishes the INTC fwnode provider. IRQ allocation validates standard or configured custom hwirq ranges and maps local interrupts as per-CPU device IRQs. ACPI init records every RINTC entry and initializes the domain for the boot hart.

## Dependencies
The driver depends on RISC-V CSR access, ISA extension detection, SMP hart mapping, OF and ACPI MADT parsing, IRQ domains, per-CPU IRQ flow, and optional Andes custom IRQ definitions.

## Integration points
The domain is the parent for RISC-V child controllers such as PLIC, APLIC direct mode, IMSIC, CLINT, and SBI IPI. ACPI helper functions expose PLIC context and IMSIC MMIO metadata to other irqchip drivers.

## Risks
Only one global `intc_domain` is supported. CSR mask/unmask functions must run on the target hart, matching the per-CPU IRQ model. Firmware with incorrect hart IDs can cause the real boot CPU node to be skipped or dependency nodes to be mis-marked.

## Test/build signals
Boot logs should report the number of local interrupts mapped and whether AIA is used. Runtime signals include handling of standard cause IDs, TOPI draining on AIA systems, Andes custom interrupt mask/unmask when compatible, and valid ACPI helper results for PLIC/APLIC/IMSIC consumers.
