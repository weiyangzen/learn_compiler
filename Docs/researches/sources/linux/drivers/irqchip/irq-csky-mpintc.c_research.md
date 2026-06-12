# Research: sources/linux/drivers/irqchip/irq-csky-mpintc.c

## Purpose
This file implements the C-SKY multiprocessor interrupt controller. It manages per-CPU local interrupts, global external interrupts, trigger configuration, SMP affinity routing, and IPIs.

## Important APIs/Data Structures
Global state includes `root_domain`, `INTCG_base`, `INTCL_base`, per-CPU `intcl_reg`, and the `__trigger` array. `csky_irq_chip` supplies EOI, mask, unmask, type, and optional affinity callbacks.

## Control Flow
Init reads `csky,num-irqs` or defaults to 256, allocates trigger storage, maps the controller through `mfcr("cr<31, 14>")`, enables global/local controllers, creates the domain, initializes each present CPU's local register pointer, installs the root handler, and registers IPI sending under SMP. The handler reads `INTCL_RDYIR` from the current CPU and dispatches that hwirq.

## Dependencies
It depends on C-SKY architecture register access, traps/IRQ hooks, SMP helpers, OF init, IRQ domains, and per-CPU MMIO register layout.

## Integration Points
It binds `csky,mpintc`. Hwirqs below 32 are mapped as per-CPU interrupts, while common external hwirqs use fasteoi handling. SMP affinity writes `INTCG_CIDSTR`, and IPIs write `INTCL_SIGR`.

## Risks
Affinity reporting calls `irq_data_update_effective_affinity()` with `cpumask_of(cpu)` even when `cpu` is encoded with `BIT(31)` for single-target routing. Trigger programming uses a global spinlock because local/global trigger registers share packed fields.

## Test/Build Signals
Runtime signals include successful root-domain creation, per-CPU local controller enable, correct IRQ type programming for level/edge modes, external IRQ routing under affinity changes, and working IPI delivery on `IPI_IRQ` 15.
