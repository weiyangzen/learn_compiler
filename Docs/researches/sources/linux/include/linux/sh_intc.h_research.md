# Research: sources/linux/include/linux/sh_intc.h

## Purpose
`sh_intc.h` defines SuperH interrupt controller descriptor structures, helper macros, event/IRQ conversion helpers, and registration APIs. It lets platform code describe interrupt vectors, groups, mask registers, priority registers, sense registers, acknowledge registers, and optional SMP/balancing metadata.

## Important APIs/data structures
- `INTC_NR_IRQS` is 512 on SuperH and 1024 otherwise.
- `evt2irq()` and `irq2evt()` convert between INTEVT event codes and IRQ numbers, with special handling when `CONFIG_CPU_HAS_INTEVT` avoids IRQ0 for platform devices.
- `struct intc_vect`, `intc_group`, `intc_subgroup`, `intc_mask_reg`, `intc_prio_reg`, and `intc_sense_reg` describe interrupt mapping and register fields.
- `struct intc_hw_desc` aggregates vectors, groups, mask registers, priority registers, sense registers, ACK registers, and subgroups with counts.
- `struct intc_desc` names an interrupt controller and adds resources, forced enable/disable IDs, suspend behavior, and hardware description.
- APIs include `register_intc_controller()`, `intc_set_priority()`, `intc_irq_lookup()`, `intc_finalize()`, and optional `register_intc_userimask()`.

## Control flow
Platform code uses macros such as `INTC_VECT`, `INTC_IRQ`, `INTC_GROUP`, `DECLARE_INTC_DESC`, and `DECLARE_INTC_DESC_ACK` to build static descriptors. Registration code consumes the arrays, maps events to IRQs, programs mask/priority/sense registers, and finalizes controller setup. Runtime priority changes go through `intc_set_priority()`.

## Dependencies
The header includes `linux/ioport.h` for resources. Configuration symbols affect descriptor fields and helper behavior: `CONFIG_SUPERH`, `CONFIG_CPU_HAS_INTEVT`, `CONFIG_INTC_BALANCING`, `CONFIG_SMP`, and `CONFIG_INTC_USERIMASK`.

## Integration points
It integrates SH interrupt-controller platform descriptions with the kernel IRQ subsystem and platform resource mapping. User interrupt masking is optionally exposed through `register_intc_userimask()`.

## Risks
Array-count helpers rely on actual arrays or NULL; passing pointers where arrays are expected would produce incorrect counts. Event/IRQ conversion changes under `CONFIG_CPU_HAS_INTEVT`. Register widths, field widths, and enum ordering must match hardware. SMP and balancing metadata are compiled conditionally, so descriptor initializers must use the provided macros.

## Test/build signals
Build signals include platform INTC descriptor compilation across SMP, balancing, and user-mask options. Runtime validation should cover IRQ lookup by enum, interrupt delivery, mask/unmask, ACK handling, priority changes, trigger sense configuration, suspend behavior when not skipped, and event conversion on CPUs with INTEVT.
