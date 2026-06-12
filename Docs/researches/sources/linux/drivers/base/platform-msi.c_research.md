# Research: sources/linux/drivers/base/platform-msi.c

## Purpose
This file implements a lightweight MSI-domain wrapper for platform devices. It creates a per-device MSI domain on top of an existing parent domain and exposes helpers to allocate and free all MSI interrupts for a platform device.

## Important APIs/Data Structures
- `platform_device_msi_init_and_alloc_irqs(struct device *dev, unsigned int nvec, irq_write_msi_msg_t write_msi_msg)`.
- `platform_device_msi_free_irqs_all(struct device *dev)`.
- `platform_msi_template`: `msi_domain_template` describing chip callbacks, domain ops, and `DOMAIN_BUS_DEVICE_MSI`.
- `platform_msi_write_msi_msg()`: bridges from irqdomain callback shape to the platform-style `irq_write_msi_msg_t`.
- `platform_msi_set_desc()`: seeds allocation arguments with `msi_desc` and hardware index.

## Control Flow
- Initialization validates that the device already has a parent MSI domain and that a message-write callback was provided.
- It creates a managed child device MSI domain with `msi_create_device_irq_domain()`, storing the provided write callback in the created domain’s data path.
- It then allocates the requested interrupt range `[0, nvec - 1]` with `msi_domain_alloc_irqs_range()`.
- Teardown is symmetric:
  `platform_device_msi_free_irqs_all()` frees all IRQs in the default device-MSI domain and removes the child domain.

## Dependencies
- IRQ domain core and generic MSI infrastructure.
- `struct device` MSI state (`dev->msi.domain`).
- Parent-domain support that fills in the remaining irq-chip behavior beyond mask/unmask and message writing.

## Integration Points
- Intended for platform devices migrating to the newer MSI parent-domain model while still supporting legacy platform MSI behavior.
- The resulting domain is devres-managed, so it follows device lifetime rather than requiring separate manual domain lifetime tracking.
- Platform drivers provide the device-specific message-programming callback.

## Risks
- The helper assumes `dev->msi.domain` is already initialized; calling it too early fails with `-EINVAL`.
- A failed domain creation returns `-ENODEV`, which is easy for drivers to misinterpret as “no MSI support” rather than setup sequencing failure.
- The message-write bridge stores a callback pointer in chip data, so parent-domain and template conventions must stay aligned.

## Test/Build Signals
- Useful runtime checks are:
  successful allocation of `nvec` vectors, message programming via the supplied callback, and full teardown with `platform_device_msi_free_irqs_all()`.
- Failure-path testing should cover:
  missing parent domain, missing callback, child-domain creation failure, and partial IRQ-allocation failure behavior in callers.
