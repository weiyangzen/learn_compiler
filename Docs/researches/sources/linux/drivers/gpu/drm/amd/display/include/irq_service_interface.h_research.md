# Research: sources/linux/drivers/gpu/drm/amd/display/include/irq_service_interface.h

## Purpose
Declares the display IRQ service interface used to enable, acknowledge, translate, and destroy DC interrupt service instances.

## Important APIs/data structures
`struct irq_service_init_data` currently carries `struct dc_context *ctx`. The public functions are `dal_irq_service_destroy`, `dal_irq_service_set`, `dal_irq_service_ack`, and `dal_irq_service_to_irq_source`.

## Control flow
Consumers create an ASIC-specific service elsewhere, then call `set` to enable or disable a `dc_irq_source`, `ack` after handling an interrupt, and `to_irq_source` to translate raw source/extension IDs into DC IRQ source enums.

## Dependencies
Depends on `struct dc_context`, `struct irq_service`, `enum dc_irq_source`, and fixed-width integer types being declared by including code.

## Integration points
Used by HPD, HPD RX, vertical update, page flip, and other display interrupt handling paths. GPIO service IRQ helpers can also map GPIO IRQs into `dc_irq_source` values consumed here.

## Risks
Raw interrupt source translation is ASIC-specific; incorrect mappings can acknowledge the wrong interrupt or miss events. The interface returns only booleans for set/ack, so detailed failure diagnostics live in implementations.

## Test/build signals
Build signals ensure each ASIC IRQ service provides compatible operations. Runtime checks should validate enable/disable, ack behavior, and raw source mapping for HPD, HPD RX, VUpdate, and other supported DC IRQ sources.
