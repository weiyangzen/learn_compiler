# Research: sources/linux/drivers/irqchip/irq-mips-gic.c

## Purpose
This driver supports the MIPS Global Interrupt Controller. It handles shared and local GIC interrupts, CPU vector routing, SMP affinity across clusters, optional IPI allocation, and CPU hotplug reinitialization.

## Important APIs/Data Structures
Global state includes `mips_gic_base`, `gic_irq_domain`, `gic_shared_intrs`, `gic_cpu_pin`, per-CPU shared interrupt masks, and IPI bitmaps. IRQ chips include level and edge shared chips, a local chip, and an all-VPE local chip used for timer/perf/FDC style interrupts. `gic_all_vpes_chip_data` stores local interrupt route/mask state for CPU hotplug restoration.

## Control Flow
`gic_of_init()` selects an available CPU vector, maps or discovers the GIC base, enables it through CM when present, reads shared interrupt count, installs either EIC vector dispatch or a chained CPU IRQ handler, creates the combined local/shared domain, registers IPI support, initializes shared register defaults on all clusters, and registers CPU hotplug startup. Dispatch reads local and shared pending/mask state, intersects shared pending bits with the per-CPU mask, and forwards hwirqs. Mapping distinguishes shared hwirqs from local hwirqs, programs routing to CPU pins and VPEs, and sets flow handlers. Type and affinity changes update polarity, trigger, dual-edge, route pin, route VPE, and per-CPU masks under `gic_lock`.

## Dependencies
It depends on MIPS CPS/CM register access, GIC register accessors, irqdomains, cpuhotplug, SMP affinity, OF address parsing, generic IPI support, and MIPS vector interrupt hooks.

## Integration Points
The compatible is `"mti,gic"`. Exported helpers `gic_get_c0_compare_int()`, `gic_get_c0_perfcount_int()`, and `gic_get_c0_fdc_int()` let timer/perf/FDC code obtain routable interrupt mappings or CPU IRQ fallbacks. `board_bind_eic_interrupt` is set for EIC shadow-set binding.

## Risks
Cluster redirect locking is complex and depends on accurate CPU affinity. IPI allocation checks a consecutive range with a loop that must match requested `nr_irqs`. Local interrupt routability varies by CPU mode and GIC control bits. Incorrect reserved CPU/IPI vector DT properties can block setup.

## Test/Build Signals
Signals include correct shared interrupt count detection, CPU vector selection, dispatch in EIC and non-EIC modes, affinity moves across clusters, IPI reservation/allocation/free, and CPU hotplug reapplying local routes and masks.
