# Research: sources/linux/drivers/pnp/interface.c

## Purpose
This file implements the sysfs user interface for PNP devices, exposing available options, current resources, IDs, and limited resource-control commands.

## Important APIs/data structures
- `struct pnp_info_buffer` is a small formatting helper for PAGE_SIZE sysfs output.
- Print helpers format port, IRQ, DMA, memory, and generic option entries.
- Sysfs attributes are `options` (read-only), `resources` (read/write), and `id` (read-only).
- `pnp_dev_groups` exports the attribute group used by `pnp_bus_type`.

## Control flow
`options_show()` iterates the device option list, groups dependent sets, and formats candidate resources. `resources_show()` reports active/disabled state plus current resources. `resources_store()` rejects attached devices, then parses commands: `disable`, `activate`, `fill`, `auto`, `clear`, `get`, and `set ...`. The `set` command clears resources and parses explicit io/mem/irq/dma/bus resource values under `pnp_res_mutex`.

## Dependencies
The file depends on PNP core structures, resource manager functions, `pnp_res_mutex`, sysfs device attributes, and user input parsing helpers.

## Integration points
The PNP bus installs `pnp_dev_groups`, so every PNP device receives these sysfs files. The resource manager implements activation, auto-configuration, and disable operations invoked from `resources_store()`. Protocol callbacks are used for `get` through `dev->protocol->get()` when available.

## Risks
The write interface can change hardware resources for unattached devices and therefore needs capability checks from the manager/protocol paths. Parsing is intentionally simple and has TODOs for disabled resources and extra flags, so it cannot round-trip every resource property. Output is bounded by PAGE_SIZE and silently stops when the formatting buffer fills.

## Test/build signals
Runtime signals include `resources`, `options`, and `id` files under PNP device sysfs directories. Writing `auto`, `clear`, `get`, `set`, `activate`, and `disable` should return errors for attached devices and should update visible resource state for configurable unattached devices.
