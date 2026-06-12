# Research: sources/linux/drivers/edac/ecs.c

## Purpose
This file implements the generic EDAC ECS sysfs descriptor builder for on-die error check scrub controls such as DDR5 ECS. Rather than driving hardware directly, it manufactures per-FRU attribute groups that delegate reads and writes to driver-supplied `edac_ecs_ops` callbacks.

## Important APIs/data structures
- `enum edac_ecs_attributes`: attribute slots for `log_entry_type`, `mode`, `reset`, and `threshold`.
- `struct edac_ecs_dev_attr`: wraps a `device_attribute` and stores the FRU index it applies to.
- `struct edac_ecs_fru_context`: per-media-FRU container for attributes, attribute pointers, and a sysfs group name such as `ecs_fru0`.
- `struct edac_ecs_context`: top-level allocation holding the FRU count and contexts.
- Macro-generated show/store functions call through `ctx->ecs.ecs_ops` to `get_*`, `set_*`, or `reset` methods.
- `edac_ecs_get_desc()`: exported entrypoint that validates inputs and calls the internal descriptor constructor.

## Control flow
- A client driver eventually reaches `edac_ecs_get_desc()` through the higher-level EDAC device feature registration path.
- `ecs_create_desc()` allocates context arrays with devres helpers so cleanup is tied to the parent device lifetime.
- For each FRU, the function populates the four attribute descriptors, initializes the backing `struct attribute` objects, assigns them into a null-terminated array, formats the group name, and stores the group into the caller-provided array.
- Sysfs visibility is dynamic: `ecs_attr_visible()` checks which callbacks exist and returns writable, read-only, or hidden modes accordingly.
- At runtime, user reads/writes of ECS sysfs nodes route into the macro-generated callbacks, which parse numeric input and call the client driver’s ECS ops against `ras_feat_dev->parent`.

## Dependencies
- Generic EDAC feature infrastructure, especially `struct edac_dev_feat_ctx` and `struct edac_ecs_ops` from the broader EDAC subsystem.
- Sysfs helpers like `__ATTR_RW`, `sysfs_attr_init()`, and `sysfs_emit()`.
- Devres-managed allocation helpers because the descriptor memory is owned by the client device lifecycle.

## Integration points
- This file is not standalone; it plugs into `edac_dev_register()` in `edac_device.c`, which installs the generated attribute groups on a synthetic EDAC bus device.
- Callback dispatch always targets `ras_feat_dev->parent`, so ECS operations are implemented by the parent hardware driver rather than by the synthetic EDAC device itself.
- FRU count comes from feature metadata, making sysfs shape depend on runtime hardware topology.

## Risks
- The interface trusts the callback table shape; mismatched `get_*`/`set_*` expectations can expose write-only or unreadable nodes incorrectly.
- Numeric parsing uses simple scalar conversions, so semantic validation is entirely pushed into the callback implementation.
- Group naming is generated with `sprintf()` into a fixed feature-name buffer; the current `ecs_fru%u` format is small, but the buffer size contract lives elsewhere.

## Test/build signals
- The file exports only descriptor-generation logic; it has no module init path of its own.
- Build success depends on the surrounding EDAC feature framework providing `edac_ecs_ops` and `edac_dev_feat_ctx` definitions.
- Runtime validation is visible through the presence and permissions of `ecs_fru*` sysfs groups under devices registered with ECS features.
