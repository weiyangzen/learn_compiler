# Research: sources/linux/drivers/edac/scrub.c

## Purpose
- Implements the generic EDAC sysfs interface for memory scrubbing features.
- Lets EDAC-capable devices expose scrub address, range, background enablement, and cycle-duration controls through a standard `scrub<N>` attribute group.

## Important APIs/Data Structures
- `enum edac_scrub_attributes`: attribute index set for address, size, enable-background, and cycle-duration fields.
- `struct edac_scrub_dev_attr`: per-instance wrapper around `struct device_attribute`.
- `struct edac_scrub_context`: owns the generated attribute array and published `attribute_group`.
- `EDAC_SCRUB_ATTR_SHOW` / `EDAC_SCRUB_ATTR_STORE`: macros that generate almost all sysfs callbacks against `struct edac_scrub_ops`.
- `edac_scrub_get_desc()`: exported entry point used by callers to obtain one attribute-group descriptor.

## Control Flow
- Generated show/store callbacks resolve the scrub instance from the wrapped attribute, retrieve `struct edac_dev_feat_ctx` with `dev_get_drvdata()`, and call the instance's `scrub_ops`.
- Read callbacks format values with `sysfs_emit()`, while write callbacks parse text with `kstrtou64()` or `kstrtoul()` before invoking setters.
- `scrub_attr_visible()` controls which attributes appear and whether they are read-only or read-write based on callback availability in `scrub_ops`.
- `scrub_create_desc()` builds a stack-local template array of instance-tagged attributes, allocates a persistent context, copies those attributes into it, initializes sysfs metadata, names the group `scrub<N>`, and returns it through `attr_groups[0]`.
- `edac_scrub_get_desc()` validates parameters and delegates to the creator.

## Dependencies
- Depends on `<linux/edac.h>` for `struct edac_scrub_ops`, `struct edac_dev_feat_ctx`, and `EDAC_FEAT_NAME_LEN`.
- Uses standard device/sysfs helpers and `devm_kzalloc()`.
- Assumes the caller has already associated a valid EDAC feature context with the feature device.

## Integration Points
- Exported helper is intended for EDAC feature devices that want a common scrub-control UI.
- The file is hardware-agnostic; all actual scrubbing operations are delegated to driver-supplied callbacks.

## Risks
- Like `mem_repair.c`, runtime safety depends on the caller providing valid `ctx->scrub[instance]` and ops tables.
- Parsed values are not range-checked here, so semantic validation is pushed into device-specific setters.
- Visibility rules silently hide unsupported attributes, which is convenient but can make capability mismatches less obvious.

## Test/Build Signals
- Build success confirms alignment with the EDAC feature ABI in `<linux/edac.h>`.
- No standalone tests or injection exist here; validation comes from successful sysfs-group creation and correct callback dispatch in consuming drivers.
- The exported `edac_scrub_get_desc()` symbol indicates intended reuse across the EDAC subsystem.
