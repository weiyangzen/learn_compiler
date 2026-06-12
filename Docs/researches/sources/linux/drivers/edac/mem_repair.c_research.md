# Research: sources/linux/drivers/edac/mem_repair.c

## Purpose
- Implements the generic EDAC memory-repair sysfs layer for devices that support repair operations such as PPR and sparing.
- Converts a driver-provided `struct edac_mem_repair_ops` table into a per-instance sysfs attribute group named `mem_repair<N>`.
- Exports the repair-type string table and the descriptor-construction entry point used by feature-capable EDAC devices.

## Important APIs/Data Structures
- `enum edac_mem_repair_attributes`: enumerates all supported sysfs attributes, including address fields, topology fields, and the write-only repair trigger.
- `struct edac_mem_repair_dev_attr`: wraps `struct device_attribute` with an `instance` selector so one implementation can serve multiple repair engines.
- `struct edac_mem_repair_context`: owns the generated attribute objects, backing `struct attribute *` array, and the `attribute_group`.
- `edac_repair_type[]`: exported string table mapping repair-type enum values to stable user-visible names.
- `edac_mem_repair_get_desc()`: exported helper that validates input and delegates to descriptor creation.

## Control Flow
- The `MR_ATTR_SHOW`, `MR_ATTR_STORE`, and `MR_DO_OP` macros generate nearly all sysfs callbacks.
- Each callback resolves the feature instance through `TO_MR_DEV_ATTR(attr)->instance`, fetches `struct edac_dev_feat_ctx` with `dev_get_drvdata()`, and then dispatches into the instance's `mem_repair_ops`.
- Read paths call the corresponding `get_*` callback and format the result with `sysfs_emit()`.
- Write paths parse userspace input with `kstrtoul()` or `kstrtou64()`, then call the matching `set_*` or `do_repair` callback.
- `mem_repair_attr_visible()` is the policy gate: it exposes attributes only when the backing ops table provides the needed callbacks, and downgrades missing setters to read-only permissions.
- `mem_repair_create_desc()` allocates one context, clones the static attribute templates, stamps the instance id into each attribute, and publishes a single attribute group through `attr_groups[0]`.

## Dependencies
- Depends on `<linux/edac.h>` for EDAC feature context types, `EDAC_FEAT_NAME_LEN`, and the `struct edac_mem_repair_ops` callback contract.
- Uses generic kernel device/sysfs helpers such as `dev_get_drvdata()`, `sysfs_attr_init()`, `devm_kzalloc()`, and `sysfs_emit()`.
- Assumes the parent EDAC feature device already owns a populated `struct edac_dev_feat_ctx` with `mem_repair[instance]` entries.

## Integration Points
- Intended to be called by EDAC feature-device registration code that wants to surface memory-repair controls under sysfs.
- The generated callbacks call into device-specific repair implementations through the ops table, so this file is purely an adapter layer and contains no hardware-specific logic.
- `EXPORT_SYMBOL_GPL(edac_repair_type)` and `EXPORT_SYMBOL_GPL(edac_mem_repair_get_desc)` make the interface available to other EDAC components.

## Risks
- Callback dispatch assumes `ctx->mem_repair[inst]` and `mem_repair_ops` are valid; invalid instance setup in the caller would fail at runtime.
- Stores accept raw numeric input and rely on lower layers for semantic validation, so malformed but parseable values can still reach hardware callbacks.
- `sprintf()` is used for the group name; the fixed `EDAC_FEAT_NAME_LEN` buffer must remain large enough for `"mem_repair"` plus the instance number.
- Visibility depends entirely on callback presence; an incomplete ops table can silently hide user-facing controls.

## Test/Build Signals
- File exports two GPL symbols, indicating it is meant to link into the wider EDAC core rather than stand alone.
- No dedicated self-test or injection path exists here; validation is mostly via successful sysfs creation and callback behavior in consuming drivers.
- Build success implicitly requires the EDAC core feature definitions in `<linux/edac.h>` to match the generated callback signatures.
