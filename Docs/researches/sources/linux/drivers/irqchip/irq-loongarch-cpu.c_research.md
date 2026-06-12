# Research: sources/linux/drivers/irqchip/irq-loongarch-cpu.c

## Purpose
This file implements the LoongArch CPU interrupt controller. It creates the root CPU irqdomain, masks/unmasks CPU interrupt bits, dispatches pending CSR interrupt bits, and initializes cascaded LoongArch interrupt controllers through OF or ACPI.

## Important APIs/Data Structures
The file holds the root `irq_domain` and exported `cpuintc_handle`. `cpu_irq_controller` provides CSR ECFG mask/unmask callbacks. `loongarch_cpu_intc_irq_domain_ops` maps one-cell CPU hwirqs to percpu IRQ handling.

## Control Flow
The top-level handler reads `CSR_ESTAT_IS`, iterates each set pending bit, and dispatches through the root domain. OF init creates a linear domain for `EXCCODE_INT_NUM`, stores the fwnode, and installs the handler. ACPI init masks CPU interrupts, allocates a named fwnode, creates the root domain, installs LPIC ACPI GSI lookup/fallback callbacks, then parses LIO PIC, EIO PIC, and optionally AVEC cascades.

## Dependencies
The driver depends on LoongArch CSR helpers, ACPI GSI registration, ACPI MADT parsing, shared Loongson irqchip headers, and downstream controllers such as LIOINTC, EIOINTC, AVEC, PCH PIC, and PCH MSI.

## Integration Points
`IRQCHIP_DECLARE()` binds `loongson,cpu-interrupt-controller` for OF. `IRQCHIP_ACPI_DECLARE()` handles `ACPI_MADT_TYPE_CORE_PIC`. The ACPI IRQ model is set to `ACPI_IRQ_MODEL_LPIC`, with domain lookup routing GSIs to LIO, LPC, or PCH domains.

## Risks
The CPU domain is global and initialized only once. ACPI cascade setup depends on multiple MADT subtables being present and parsed in the right order. The fallback GSI-to-IRQ path only handles PCH IRQ ranges. Mask/unmask directly changes CPU ECFG bits, so incorrect hwirq values affect CPU interrupt pins globally.

## Test/Build Signals
Build requires LoongArch and optional OF/ACPI paths. Runtime signals include successful top-level handler installation, correct dispatch of CSR pending bits, successful MADT cascade initialization, and valid ACPI GSI routing for CPU, LPC, and PCH ranges.
