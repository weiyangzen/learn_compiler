# Research: sources/linux/drivers/irqchip/irq-sifive-plic.c

## Purpose
This file implements the RISC-V Platform-Level Interrupt Controller (PLIC), including DT and ACPI probing, per-hart context setup, interrupt priority/enable programming, affinity routing, suspend/resume state save, and SoC quirks for edge interrupts and CP100 claim-register behavior.

## Important APIs/Data Structures
`struct plic_priv` holds global PLIC state: fwnode, usable CPUs, irq domain, MMIO base, quirks, total IRQs, register group count, saved priorities, ACPI GSI base, and PLIC ID. `struct plic_handler` is per-CPU state with hart claim/threshold registers, enable registers, saved enable bitmap, and lock. `plic_chip` handles level/fasteoi IRQs; `plic_edge_chip` handles edge IRQs on quirked controllers. `plic_irqdomain_ops` translates, allocates, and frees IRQ mappings.

## Control Flow
`plic_probe()` maps registers, parses interrupt/context counts, allocates state, walks firmware contexts, and binds each external-interrupt context to its CPU. It disables each source per context and initializes priority registers. It then creates a linear irqdomain and, once all online CPUs have handlers, installs a chained handler on the local RISC-V external interrupt. Normal handling repeatedly reads `CONTEXT_CLAIM` and dispatches hwirqs through the domain; EOI writes the claimed hwirq back. CP100 handling isolates one enabled pending interrupt before reading claim to avoid the erratum.

## Dependencies
The driver depends on RISC-V hart/CPU mapping helpers, irqdomain, chained irq handling, syscore operations, CPU hotplug callbacks, optional ACPI RINTC helpers, and firmware properties such as `riscv,ndev`.

## Integration Points
DT compatibles include `sifive,plic-1.0.0`, `riscv,plic0`, `andestech,nceplic100`, `thead,c900-plic`, `ultrarisc,cp100-plic`, plus early probing for `allwinner,sun20i-d1-plic`. ACPI uses `RSCV0001`. The domain is also a parent for downstream hierarchical controllers such as MSI or local routers.

## Risks
Global state assumes one chained parent IRQ and per-CPU handlers shared across possible PLIC instances. Context ordering is fragile in M-mode/S-mode filtering. Edge-trigger support is quirk-gated. The file contains a duplicated `IRQ_TYPE_LEVEL_HIGH` case and a duplicated ACPI context-count assignment, which are local build/review signals to inspect.

## Test/Build Signals
Build coverage comes from `builtin_platform_driver(plic_driver)` and `IRQCHIP_DECLARE` early init. Runtime signals include the probe info line reporting interrupt and context counts, CPU hotplug start/stop paths, suspend/resume restoration, and interrupt delivery across affinity changes.
