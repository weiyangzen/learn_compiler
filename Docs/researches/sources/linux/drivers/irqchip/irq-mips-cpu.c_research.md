# Research: sources/linux/drivers/irqchip/irq-mips-cpu.c

## Purpose
This file implements the base MIPS CPU interrupt controller domain for the eight CPU interrupt sources. It also supports MIPS MT software-interrupt IPIs when generic IPI domains are enabled.

## Important APIs/Data Structures
Global `irq_domain` represents the CPU interrupt domain, and optional `ipi_domain` represents software IPI allocation. `mips_cpu_irq_controller` masks/unmasks CPU status bits. `mips_mt_cpu_irq_controller` adds MT startup/ack behavior and optional `ipi_send_single`. `struct cpu_ipi_domain_state` tracks allocation of the two software interrupt hwirqs.

## Control Flow
`__mips_cpu_irq_init()` masks all CPU interrupts, clears cause bits, creates a legacy eight-entry domain, and registers an IPI hierarchy when MIPS MT is present. `plat_irq_dispatch()` reads pending cause/status bits, reports spurious if none are set, selects IPI or normal domain for software interrupts, and calls `do_domain_IRQ()`. Mapping selects the MT chip for hwirqs 0-1 on MT CPUs, optionally installs vectored interrupt handlers, and uses `handle_percpu_irq`. IPI allocation assigns free software interrupt hwirqs, mirrors data into the parent domain, and marks them level-high.

## Dependencies
It depends on MIPS CP0 status/cause helpers, MIPS MT VPE accessors, irqdomains, generic IPI support when configured, and architecture setup symbols such as `MIPS_CPU_IRQ_BASE`.

## Integration Points
Non-DT code can call `mips_cpu_irq_init()`. DT registration uses `"mti,cpu-interrupt-controller"`. Other MIPS irqchips, such as MIPS GIC, can fall back to this domain for local interrupts that are not GIC-routable.

## Risks
The weak `plat_irq_dispatch()` can be overridden by platform code, so behavior may differ. Software IPI support only works for sibling VPEs in the local core and warns otherwise. Legacy domain numbering is fixed at `MIPS_CPU_IRQ_BASE`.

## Test/Build Signals
Signals include CP0 mask/unmask operations, correct dispatch order from pending bits, MT IPI delivery by setting remote VPE cause bits, and DT/legacy initialization both creating an eight-source domain.
