# Research: sources/linux/kernel/irq/devres.c

## Purpose
Provides device-managed wrappers for IRQ requests, IRQ descriptor allocation, generic IRQ chip setup, and IRQ domain instantiation so resources are automatically released when a device is detached.

## Important APIs/data structures
Resource records include `struct irq_devres`, `struct irq_desc_devres`, and `struct irq_generic_chip_devres`. Public APIs include `devm_request_threaded_irq()`, `devm_request_any_context_irq()`, `devm_free_irq()`, `__devm_irq_alloc_descs()`, `devm_irq_alloc_generic_chip()`, `devm_irq_setup_generic_chip()`, and `devm_irq_domain_instantiate()`.

## Control flow
Request helpers allocate a devres record before calling the normal IRQ request API. On success they store IRQ and `dev_id` and attach the record; on failure they free the record and return/log the error through `dev_err_probe()`. Manual `devm_free_irq()` matches the resource and releases it. Descriptor and generic-chip helpers follow the same pattern: allocate resource metadata, call the core allocator/setup routine, and register a release callback that undoes the operation.

## Dependencies
Depends on device resource management, core IRQ request/free APIs, descriptor alloc/free, optional generic-chip support, optional irqdomain support, and device error-probe logging.

## Integration points
Used by drivers to bind IRQ lifetime to device lifetime. It wraps core functions from `manage.c`, `irqdesc.c`, `generic-chip.c`, and irqdomain code without changing their semantics.

## Risks
`devm_free_irq()` must use the same `dev_id` used during request or the resource match fails and warns. Managed cleanup order matters for drivers that also use other devres-backed hardware resources. Request failures already log, so callers should not duplicate noisy messages.

## Test/build signals
Core devm request/free helpers build unconditionally with IRQ core; generic-chip and irqdomain helpers depend on their configs. Signals include automatic free on device teardown, correct manual release matching, and no leaked descriptors/domains after probe failure.
