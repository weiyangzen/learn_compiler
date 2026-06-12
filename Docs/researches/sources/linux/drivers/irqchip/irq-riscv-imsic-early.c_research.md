# Research: sources/linux/drivers/irqchip/irq-riscv-imsic-early.c

## Purpose
This file performs early RISC-V IMSIC setup for local interrupt delivery and IPIs before the platform MSI domain is fully registered.

## Important APIs/data structures
- `imsic_parent_irq` stores the RISC-V INTC external interrupt mapping used as the chained parent.
- `imsic_noipi` is an early-boot option controlled by `irqchip.riscv_imsic_noipi`.
- `imsic_handle_irq()` reads `CSR_TOPEI`, handles IMSIC IPIs, and dispatches local IMSIC vector IDs.
- `imsic_early_dt_init()` and `imsic_early_acpi_init()` set up IMSIC state from firmware.

## Control flow
Early DT or ACPI init calls `imsic_setup_state()`, creates the RISC-V INTC external interrupt mapping, initializes IPI muxing unless disabled, installs the chained IMSIC handler, registers CPU hotplug startup/dying callbacks, and registers a CPU PM notifier. The handler synchronizes pending local state, drains `TOPEI`, processes IPI IDs specially, validates local IDs, and dispatches the vector stored in per-CPU state.

## Dependencies
The file depends on the IMSIC state layer, RISC-V INTC domain discovery, CPU hotplug, CPU PM notifiers, IPI mux support, OF irqchip declarations, ACPI MADT IMSIC parsing, and optional PCI MSI fwnode provider registration.

## Integration points
DT systems use `IRQCHIP_DECLARE(riscv_imsic, "riscv,imsics", ...)` and clear `OF_POPULATED` so the later platform driver still probes. ACPI systems allocate a named IMSIC fwnode, call the platform MSI setup early, and expose `imsic_acpi_get_fwnode()` to APLIC and RPMI MSI code.

## Risks
The implementation assumes one global IMSIC state object. IPI functionality can continue even if later MSI domain registration fails, which is intentional but can mask partial setup failures. The chained handler indexes `lpriv->vectors[local_id]`, so state setup must validate `nr_ids` and allocate all per-CPU vector tables correctly.

## Test/build signals
Boot logs should show IMSIC IPI provisioning unless disabled, CPU hotplug should enable parent percpu IRQs and local delivery, `CPU_PM_EXIT` should restore local hardware state, and later platform probing should create the MSI domain without fwnode mismatch.
