# Research: sources/linux/drivers/pnp/base.h

## Purpose
`base.h` is the private header for the PNP core and protocol backends. It declares shared subsystem globals, internal registration helpers, resource-option structures, resource list helpers, and debug macros.

## Important APIs/data structures
- Externs include `pnp_lock`, `pnp_dev_groups`, and `pnp_bus_type`.
- Internal APIs include `pnp_register_protocol()`, `pnp_alloc_dev()`, `pnp_alloc_card()`, `pnp_add_device()`, `pnp_add_card()`, and `pnp_add_card_device()`.
- Resource option types are `struct pnp_port`, `struct pnp_irq`, `struct pnp_dma`, `struct pnp_mem`, and `struct pnp_option`.
- `pnp_irq_mask_t` stores up to 256 IRQ candidates.
- Option flags encode independent/dependent status, dependent-set number, and priority.
- `struct pnp_resource` wraps a kernel `struct resource` for PNP resource lists.
- `pnp_dbg()` compiles to conditional device debug output when `CONFIG_PNP_DEBUG_MESSAGES` is enabled.

## Control flow
Inline helpers decode option flags and allocate a new dependent option set by incrementing `dev->num_dependent_sets`. The debug macro either checks runtime `pnp_debug` or compiles to a no-op depending on configuration.

## Dependencies
The header depends on public PNP structures from `<linux/pnp.h>`, resource flag definitions, list handling, and optional ISA DMA API declarations.

## Integration points
All listed PNP core/protocol files include this header to share private resource registration and device/card helpers. Protocol parsers populate `struct pnp_option` lists with the registration functions declared here; the manager consumes those options to assign resources.

## Risks
The option flag bit layout is shared across parsers, quirks, sysfs printing, and the resource manager; changing it requires coordinated updates. `pnp_new_dependent_set()` mutates the device count directly, so callers must invoke it exactly once per new set. Debug code depends on consistent `pnp_debug` visibility.

## Test/build signals
Build signals include all PNP core files compiling against this header under combinations with and without `CONFIG_ISA_DMA_API` and `CONFIG_PNP_DEBUG_MESSAGES`. Runtime signals include correct dependent-set numbering in sysfs `options` output.
