# Research: sources/linux/include/linux/mux/driver.h

## Purpose
This header defines the provider-side API for mux controller drivers. It supplies the core `mux_chip` and `mux_control` structures, provider callbacks, allocation/registration helpers, and indexing utilities.

## Important APIs/Data Structures
- `struct mux_control_ops` provides the provider `set()` callback.
- `struct mux_control` stores a semaphore lock, owning chip, cached state, state count, idle state, and last-change timestamp.
- `struct mux_chip` embeds a device, controller count, ID, operations, and a flexible array of controls.
- `mux_chip_priv()` returns private memory reserved by `mux_chip_alloc()`.
- `mux_chip_alloc()`, `mux_chip_register()`, `mux_chip_unregister()`, `mux_chip_free()`, and devm variants manage provider lifecycle.
- `mux_control_get_index()` computes a control index within its chip.

## Control Flow
Providers allocate a chip with a controller count and private data size, fill provider-controlled fields such as `states`, `idle_state`, and `ops`, then register the chip. Consumers select states through the core, which locks each `mux_control`, compares/updates cached state, and calls the provider `set()` operation.

## Dependencies
The header depends on mux device-tree binding constants, `linux/device.h`, `linux/ktime.h`, and `linux/semaphore.h`.

## Integration Points
It integrates hardware mux drivers with the mux core and consumer API. Device model embedding allows mux chips to appear as kernel devices, while devm helpers bind lifetime to the parent device.

## Risks
Drivers must not mutate core-owned fields such as `cached_state` after registration. Incorrect `states` or `idle_state` values can expose invalid selections to consumers. The private data pointer depends on the flexible-array allocation layout, so providers must allocate through the mux helpers.

## Test/Build Signals
Provider build tests should compile drivers using allocation and registration helpers. Runtime signals include successful registration/unregistration, correct `set()` callback invocation, state caching, idle-state behavior, and contention serialization via the control semaphore.
