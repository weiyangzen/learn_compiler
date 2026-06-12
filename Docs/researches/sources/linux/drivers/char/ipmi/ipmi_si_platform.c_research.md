# Research: sources/linux/drivers/char/ipmi/ipmi_si_platform.c

## Purpose
Implements platform-bus discovery for SI-based IPMI devices coming from generic platform properties, device tree, ACPI, DMI-created devices, and hardcoded platform instances.

## Important APIs/data structures
- `platform_ipmi_probe()`: reads generic device properties such as `addr-source`, `ipmi-type`, `reg-size`, `reg-shift`, resources, `slave-addr`, and optional IRQ.
- `of_ipmi_probe()`: parses OF resources and `reg-size`/`reg-spacing`/`reg-shift`, then calls `ipmi_si_add_smi()`.
- `acpi_ipmi_probe()`: evaluates `_IFT` and optional `_GPE`, derives slave address, requests `acpi_ipmi`, and registers the SI.
- `ipmi_platform_driver`: unifies the probe/remove entry points across these discovery mechanisms.
- ACPI GPE helpers: `acpi_gpe_irq_setup()` and cleanup.

## Control flow
- `ipmi_probe()` tries OF first, then ACPI, then the generic platform-property path.
- Resource parsing uses `platform_get_mem_or_io()` and infers spacing from the second resource when present.
- ACPI probe decodes interface type via `_IFT`, prefers `_GPE` over normal IRQs, and ignores SSIF entries because they are handled elsewhere.
- Removal is centralized through `ipmi_si_remove_by_dev()`; helper `ipmi_remove_platform_device_by_name()` unregisters generated platform devices by name.

## Dependencies
- Platform bus, OF, ACPI, firmware property APIs, and optional DMI helpers.
- Shared SI core helpers and DMI slave-address decode support.

## Integration points
- Common bridge from firmware descriptions to `ipmi_si_add_smi()`.
- Can register standard IRQ handlers or ACPI GPE-backed interrupt handling.
- Uses generated platform devices named `dmi-ipmi-si`, `hardcode-ipmi-si`, and `hotmod-ipmi-si`.

## Risks
- Multiple discovery paths overlap; ordering matters for which description wins.
- Property/resource errors degrade to `-EINVAL`/`-ENODEV`, so malformed firmware can hide otherwise working hardware.
- ACPI GPE setup may fail and silently force polling by zeroing `io->irq`.

## Test/build signals
- Build signals are the OF and ACPI match tables, driver registration, and module parameters `tryplatform`, `tryacpi`, `tryopenfirmware`, and `trydmi`.
- Runtime signals include probe logs describing address source, address space, regsize/spacing, and IRQ selection.
