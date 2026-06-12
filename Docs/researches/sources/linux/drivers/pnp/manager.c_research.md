# Research: sources/linux/drivers/pnp/manager.c

## Purpose
This file implements PNP resource assignment, conflict checking integration, automatic configuration, activation, and disabling of devices.

## Important APIs/data structures
- `pnp_res_mutex` serializes resource list changes and protocol reads.
- Assignment helpers choose concrete IO, memory, IRQ, and DMA resources from parsed `pnp_option` rules.
- Public APIs are `pnp_init_resources()`, `pnp_auto_config_dev()`, `pnp_start_dev()`, `pnp_stop_dev()`, `pnp_activate_dev()`, and `pnp_disable_dev()`.
- The code uses `pnp_check_port()`, `pnp_check_mem()`, `pnp_check_irq()`, and optionally `pnp_check_dma()` to avoid conflicts.

## Control flow
Auto-configuration first tries independent options and dependent set 0, then tries later dependent sets until assignment succeeds. Assignment clears previous automatically assigned resources, walks option rules matching the selected set, and appends concrete resources. Activation ensures resources are assigned, calls the protocol `set()` callback, and marks the device active. Disable calls protocol `disable()`, marks inactive, and removes automatically assigned resources so other devices can use them.

## Dependencies
The manager depends on the PNP option/resource structures, protocol capability helpers from public PNP headers, conflict-check helpers from `resource.c`, and protocol callbacks implemented by ACPI, PNPBIOS, or ISA PnP.

## Integration points
The PNP bus probe path activates or disables devices through this file, and sysfs `resources_store()` invokes the same APIs. Protocol backends supply parsed option lists and set/disable operations that actually program hardware or firmware.

## Risks
Resource assignment uses legacy heuristics, including an i386-oriented IRQ priority table and optional ISA DMA handling. If a rule has zero alignment or an exhausted range, assignment fails with `-EBUSY`. Existing manually supplied resources are preserved with updated flag bits, so stale resources can affect auto-config results. Activation writes hardware resources through protocol callbacks without further validation beyond assignment.

## Test/build signals
Runtime signals include `activated` and `disabled` logs, visible sysfs resource changes, successful conflict avoidance against existing resources, and correct fallback among dependent sets. Builds with and without `CONFIG_ISA_DMA_API` should compile.
