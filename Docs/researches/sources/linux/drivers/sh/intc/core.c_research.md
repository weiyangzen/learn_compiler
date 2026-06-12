# Research: sources/linux/drivers/sh/intc/core.c

## Purpose
Implements registration and lifecycle support for SH INTC controllers. It maps controller resources, builds internal register/IRQ metadata, associates event vectors with Linux IRQs, installs irq_chip handlers, manages suspend/resume state, and exposes controller devices.

## Important APIs/Data Structures
Global state includes `intc_list`, `intc_big_lock`, `nr_intc_controllers`, `default_prio_level`, and `intc_prio_level`. Public/internal APIs include `register_intc_controller`, `intc_get_dfl_prio_level`, `intc_get_prio_level`, `intc_set_prio_level`, and the bus type `intc_subsys`.

## Control Flow
Registration allocates `struct intc_desc_int`, maps resource windows, records all mask/priority/sense/ack/subgroup registers, initializes the IRQ domain, maps each vector to a Linux IRQ, records enum-to-IRQ translation, installs the chip and level handler, configures primary/secondary mask methods, sets priority/sense/ack/distribution metadata, handles duplicate vectors by chained redirection, initializes subgroups, applies force-enable/disable bits, and appends the controller to `intc_list`. Device init later registers syscore suspend/resume hooks and creates one device per controller with a `name` attribute.

## Dependencies
Depends on Linux IRQ descriptors, irqdomain, radix trees, raw spinlocks, resource/ioremap APIs, sorting, syscore, device model, and all internal INTC helper files.

## Integration Points
Platform code calls `register_intc_controller` with a `struct intc_desc`. Other INTC files consume the resulting controller list, irqdomain, chip, register arrays, and enum translation data. Suspend/resume integrates with syscore to restore enabled and wakeup IRQs.

## Risks
Registration is early-init code using `GFP_NOWAIT`; allocation failures abort the controller. Register handle encoding limits register indexes to 8 bits, enforced by `BUG_ON(k > 256)`. Duplicate vector redirection and VIRQ subgroup mapping make IRQ topology nontrivial. Force-enable/disable ordering matters because forced bits are touched both before and after IRQ registration.

## Test/Build Signals
Build with `CONFIG_SH_INTC`. Runtime signals include controller registration logging, correct vector-to-IRQ mapping, duplicate vector redirection, force bit behavior, subgroup finalization, sysfs `intc` device creation, and suspend/resume preserving enabled and wakeup IRQs.
