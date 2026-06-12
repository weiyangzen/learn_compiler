# Research: sources/linux/drivers/bus/fsl-mc/fsl-mc-msi.c

## Purpose
Provides MSI-domain glue for `fsl-mc` devices. It creates or locates the proper IRQ domain, derives MC-specific hardware IRQ numbers, and programs firmware-visible IRQ configuration for root DPRCs and child objects.

## Important APIs/data structures
- `fsl_mc_msi_create_irq_domain()`: wraps `msi_create_irq_domain()` after patching MSI-domain and irq-chip operations for MC semantics.
- `fsl_mc_find_msi_domain()`: finds the correct MSI domain from OF `msi-map`/fallback domain or ACPI IORT using the device ICID.
- `fsl_mc_msi_domain_alloc_irqs()` / `fsl_mc_msi_domain_free_irqs()`: public allocation/free helpers around generic MSI domain APIs.
- `fsl_mc_domain_calc_hwirq()`: derives an MC-readable hwirq by combining ICID and `msi_index`.
- `__fsl_mc_msi_write_msg()` / `fsl_mc_msi_write_msg()`: program the firmware-side IRQ target address and data.
- `struct fsl_mc_device_irq`, `struct dprc_irq_cfg`: external structures consumed to map Linux MSI descriptors to MC firmware IRQ configuration.

## Control flow
- Domain creation updates generic MSI-domain ops when requested:
  - `set_desc` is installed to attach MC-specific `hwirq` derivation.
  - `irq_write_msi_msg` is installed so Linux MSI message programming also reprograms the MC firmware object.
- `fsl_mc_msi_write_msg()` gets the `msi_desc`, identifies the root MC bus device and indexed IRQ resource, caches the message in `msi_desc->msg`, and delegates firmware programming.
- `__fsl_mc_msi_write_msg()` skips zero-address teardown writes, then:
  - calls `dprc_set_irq()` when the IRQ belongs to the DPRC itself
  - calls `dprc_set_obj_irq()` when the IRQ belongs to a child object under that DPRC
- `fsl_mc_find_msi_domain()` walks up to the root DPRC and resolves the effective domain using:
  - OF `msi-map` keyed by ICID
  - OF parent-domain fallback when `msi-map` is absent
  - ACPI IORT on non-DT systems
- Allocation first prepares per-device MSI data with `msi_setup_device_data()`, then calls `msi_domain_alloc_irqs_range()` for the requested count.

## Dependencies
- Generic IRQ/MSI subsystems: `irqdomain`, `msi`, `irq_chip`, `msi_desc`.
- OF MSI mapping helpers and ACPI IORT helpers.
- MC command wrappers from the private header: `dprc_set_irq()`, `dprc_set_obj_irq()`.
- Root-DPRC discovery helpers from `fsl-mc-bus.c`.

## Integration points
- Consumed by the rest of the `fsl-mc` bus stack when child devices need MSI setup.
- Relies on parent DPRC bus state established by `fsl_mc_bus_probe()` and device creation in `fsl_mc_device_add()`.
- Integrates with the Linux generic MSI framework rather than defining a standalone interrupt controller.

## Risks
- MSI programming silently ignores teardown writes with zero message addresses; that matches MC expectations but can obscure unexpected callers.
- Domain lookup behavior differs between OF `msi-map`, OF fallback, and ACPI IORT, so boot-environment mismatches can break interrupts.
- The decimal-style `hwirq` encoding is for readability, not protocol necessity; very large ICID spaces could make debugging output awkward.
- Firmware programming failures only log errors; callers may still hold allocated Linux IRQ descriptors without working hardware delivery.

## Test/build signals
- Successful integration is visible when `msi_domain_alloc_irqs_range()` completes and firmware IRQ programming does not log `dprc_set_irq()` / `dprc_obj_set_irq()` failures.
- Build coverage is indirect through exported helper references from other `fsl-mc` code.
- Runtime validation comes from functional MSI delivery on root DPRCs and child MC objects across DT and ACPI systems.
