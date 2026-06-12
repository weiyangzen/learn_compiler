# Research: sources/linux/drivers/crypto/ccp/sp-platform.c

## Purpose
Implements the non-PCI platform-driver transport for SP hardware, primarily for arm64/Seattle-style deployments. It maps device-tree or ACPI described resources into the generic SP core.

## Important APIs/Data Structures
- `sp_platform_probe()`, `sp_platform_remove()`, and optional PM callbacks are the platform-driver lifecycle hooks.
- `struct sp_platform` stores DMA coherency information and IRQ count.
- `dev_vdata[]`, `sp_acpi_match[]`, and `sp_of_match[]` define the single supported hardware description for this transport.

## Control Flow
- Probe allocates `struct sp_device` and `struct sp_platform`, resolves the correct `sp_dev_vdata` from OF or ACPI, maps the MMIO resource, determines DMA coherency, sets the SP `axcache` policy, programs a 48-bit DMA mask, fetches one or two IRQs, stores driver data, and calls `sp_init()`.
- If only one IRQ exists it is shared by PSP and CCP; if two exist they are assigned individually.
- Remove delegates entirely to `sp_destroy()`, and suspend/resume forward to generic SP power-management helpers.

## Dependencies
- Uses the generic SP core and the CCP child driver; unlike PCI transport, this file does not wire in PSP-specific sysfs or PCI master-selection logic.
- Depends on OF and ACPI matching plus platform resource helpers.

## Integration Points
- Registered by `sp_platform_init()` and consumed on arm64 builds through `sp_mod_init()` in `sp-dev.c`.
- Supplies coherent/non-coherent DMA attribute information that influences CCP behavior through `sp->axcache`.

## Risks
- This transport has a much narrower hardware matrix than PCI; assumptions around one vdata entry and fixed BAR/resource layout are explicit.
- Failure to set DMA attributes correctly would affect hardware cacheability semantics for child engines.

## Test/Build Signals
- `MODULE_DEVICE_TABLE(acpi, ...)` and `MODULE_DEVICE_TABLE(of, ...)` provide the main build/runtime discoverability hooks.
- Testing should cover both one-IRQ and two-IRQ resource descriptions plus coherent and non-coherent DMA cases if hardware exists.
