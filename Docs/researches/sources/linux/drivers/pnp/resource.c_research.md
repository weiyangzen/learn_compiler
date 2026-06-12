# Research: sources/linux/drivers/pnp/resource.c

## Purpose
Implements PnP resource option registration, current-resource list management, conflict checks, possible-configuration lookup, range-reservation lookup, and boot-parameter reservations for IRQ, DMA, I/O, and memory resources.

## Important APIs/Data Structures
Important entry points include `pnp_register_irq_resource`, `pnp_register_dma_resource`, `pnp_register_port_resource`, `pnp_register_mem_resource`, `pnp_free_options`, `pnp_check_port`, `pnp_check_mem`, `pnp_check_irq`, `pnp_check_dma` when ISA DMA is enabled, `pnp_get_resource`, `pnp_add_resource`, typed `pnp_add_*_resource` helpers, `pnp_possible_config`, and `pnp_range_reserved`. Key data structures are `struct pnp_option`, typed option payloads such as `struct pnp_irq` and `struct pnp_port`, `struct pnp_resource`, and the static reservation arrays populated by `pnp_reserve_*=` kernel parameters.

## Control Flow
Option registration allocates a `struct pnp_option`, fills the type-specific limits or masks, appends it to `dev->options`, and emits debug output. Conflict checking skips disabled resources, probes global kernel resource ownership when the device is inactive, checks command-line reservations, then compares against the device's own resource list and all other PnP devices. Current resources are appended to `dev->resources` through `pnp_new_resource`, while possible-configuration checks scan option lists for exact I/O or memory starts and sizes or IRQ/DMA bit membership.

## Dependencies
The file depends on the PnP core list model from `<linux/pnp.h>` and `base.h`, generic `struct resource` flags, kernel resource allocators (`request_region`, `request_mem_region`, `request_irq`, ISA DMA APIs), PCI IRQ scanning when `CONFIG_PCI` is enabled, libata legacy IDE IRQ constants, and early boot `__setup` parsing.

## Integration Points
PnP protocol backends feed decoded firmware resources through the registration helpers, PnP managers and drivers query current resources with `pnp_get_resource`, and system reservation code uses these resource lists. PCI integration penalizes ISA IRQs and treats PCI and legacy IDE IRQ ownership as conflicts during PnP assignment.

## Risks
Range comparisons use stored start/end values directly, so disabled, window, zero-length, or malformed resources must be flagged correctly by producers. The reservation arrays for I/O and memory are interpreted as start/size pairs but are fixed-size and silently stop parsing. IRQ probing with a dummy handler and resource probing can be architecture-sensitive, and PCI legacy IDE detection is conservative by design.

## Test/Build Signals
Build coverage follows the PnP core plus optional `CONFIG_PCI` and `CONFIG_ISA_DMA_API` branches. Useful tests include booting with each `pnp_reserve_*=` parameter, assigning overlapping and non-overlapping PnP resources, checking disabled/window resources, verifying PCI legacy IDE IRQ conflicts, and exercising option lookup for I/O, memory, IRQ, and DMA possibilities.
