# Research: sources/linux/drivers/acpi/device_sysfs.c

## Purpose
Provides sysfs and uevent support for ACPI devices and ACPI data subnodes, including modalias generation, standard ACPI metadata attributes, eject support, and recursive exposure of non-device ACPI namespace subnodes.

## Important APIs/Data Structures
- `struct acpi_data_node_attr` and `acpi_data_node_ktype`: infrastructure for exposing ACPI data-only subnodes in sysfs.
- Path helpers: `acpi_object_path()` and `data_node_show_path()`.
- Modalias builders: `create_pnp_modalias()`, `create_of_modalias()`, `__acpi_device_uevent_modalias()`, `acpi_device_uevent_modalias()`, `acpi_device_modalias()`.
- Standard attributes: `modalias`, `hid`, `cid`, `uid`, `adr`, `path`, `description`, `sun`, `hrv`, `status`, `eject`, `power_state`, `real_power_state`.
- Visibility policy: `acpi_show_attr()` and `acpi_attr_is_visible()`.
- Subnode exposure/cleanup: `acpi_expose_nondev_subnodes()` and `acpi_hide_nondev_subnodes()`.
- Public hooks: `acpi_device_setup_files()` and `acpi_device_remove_files()`.

## Control Flow
For real ACPI devices, the file supplies an attribute group (`acpi_groups`) whose visibility is decided dynamically from the ACPI object’s capabilities and flags. Attribute reads either return cached/struct fields or evaluate firmware methods like `_STR`, `_SUN`, `_HRV`, `_STA`, or `_CID`. The `eject` write path validates the hotplug/ejectability state, takes a device reference, and schedules an ACPI hotplug eject operation with `_OST` failure reporting on errors.

Modalias handling is split between PNP-style ACPI IDs and DT-compatible strings stored in `_DSD`. Uevent generation appends `MODALIAS=` into the uevent buffer, while the sysfs `modalias` file can return one or both newline-separated forms.

For non-device subnodes in ACPI `_DSD`-derived data, `acpi_device_setup_files()` recursively creates kobjects for each `struct acpi_data_node`, attaches a default `path` attribute when a handle exists, and mirrors nested subnode structure in sysfs. Removal walks the tree in reverse order and drops kobject references.

## Dependencies
- ACPI core for namespace names, object info, hotplug scheduling, `_STR`/`_STA`/`_CID`/`_SUN`/`_HRV` evaluation, and ACPI companion matching.
- Linux sysfs/kobject/device infrastructure.
- NLS UTF-16 to UTF-8 conversion for `_STR`.
- ACPI PM helpers from `device_pm.c` for power-state strings and actual power-state queries.

## Integration Points
- Used by the ACPI device core to populate standard sysfs files for every ACPI device.
- Supplies modalias data used by userspace module auto-loading.
- Exposes ACPI data-only subnodes so firmware-described properties can be inspected below device kobjects.
- Integrates with ACPI hotplug/eject flow through the writable `eject` attribute.

## Risks
- Modalias generation must be careful with buffer sizing; both PNP and OF builders return `-ENOMEM` on truncation and are part of the uevent path.
- The `description` attribute assumes `_STR` returns a UTF-16 buffer; malformed firmware data can turn into `-EIO` or garbled text.
- Recursive subnode exposure depends on balanced `kobject_init_and_add()`/`kobject_put()` and completion handling in `acpi_data_node_release()`.
- The eject sysfs path can trigger real hardware removal; incorrect visibility or validation would be high impact.

## Test/Build Signals
- Active whenever ACPI device sysfs support is in use; visible through per-device attributes under the ACPI bus hierarchy.
- Useful runtime checks include correct conditional attribute visibility, correct modalias strings, nested data-node visibility, and functioning `eject`.
- Attribute-specific failures show up as read errors from sysfs or ACPI method evaluation failures in kernel logs.
