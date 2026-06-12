# Research: sources/linux/drivers/cdx/cdx_msi.c

## Purpose
This file provides MSI domain support for CDX devices. It bridges Linux generic MSI allocation and irq_chip callbacks to CDX controller firmware operations that program per-device MSI address/data and enable or disable MSI delivery.

## Important APIs/data structures
- `cdx_enable_msi()` and `cdx_disable_msi()`: exported helpers that turn MSI delivery on or off through controller `dev_configure`.
- `cdx_msi_irq_chip`: irq chip implementation with parent-mask/unmask/eoi delegation and custom MSI message write handling.
- `cdx_msi_prepare()`: maps the CDX MSI device ID through DT `msi-map` into the parent MSI domain’s device ID namespace.
- `cdx_msi_domain_init()`: creates a child MSI irq domain on top of the parent ITS/domain discovered from DT.

## Control flow
- A controller calls `cdx_msi_domain_init()` during probe.
- When a CDX endpoint driver allocates MSI vectors, the MSI core invokes `cdx_msi_prepare()` and `cdx_msi_set_desc()` to populate allocation metadata and a unique hwirq.
- Writes to MSI address/data do not immediately hit firmware. `cdx_msi_write_msg()` caches the message and marks `msi_write_pending`.
- On `irq_bus_sync_unlock`, `cdx_msi_write_irq_unlock()` emits a `CDX_DEV_MSI_CONF` request via the controller callback outside the per-device mutex.

## Dependencies
- Generic MSI and irqdomain infrastructure.
- Public CDX device/controller types from `<linux/cdx/cdx_bus.h>`.
- DT `msi-map` and parent IRQ domain discovery.

## Integration points
- Endpoint MSI programming is ultimately delegated to controller `dev_configure`, which in this tree is implemented by `cdx_controller.c` and forwarded to MCDI commands.
- The parent IRQ domain is expected to be a nexus-style MSI domain such as GIC ITS.
- Per-device `irqchip_lock`, `msi_dev_id`, and `msi_index` come from bus-core device setup.

## Risks
- Firmware programming is deferred until unlock, so any path that assumes `irq_write_msi_msg` is immediately side-effecting would be wrong.
- `cdx_msi_domain_init()` hard-requires a valid `msi-map`; misdescribed DT nodes disable MSI entirely.
- `cdx_msi_write_irq_unlock()` ignores the return value of `dev_configure`, so runtime MSI programming failures are not surfaced through the irq_chip API.

## Test/build signals
- Built with `CONFIG_CDX_BUS`; runtime use also depends on `CONFIG_GENERIC_MSI_IRQ`.
- Successful probe logs include MSI domain creation debug output.
- Practical validation is MSI vector allocation for a CDX endpoint and observable firmware programming through `CDX_DEV_MSI_CONF` and `CDX_DEV_MSI_ENABLE`.
