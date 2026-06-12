# Research: sources/linux/drivers/firmware/dmi-id.c

## Purpose
This file exports selected SMBIOS/DMI identity fields to userspace under the `dmi` class, primarily as `/sys/class/dmi/id/...`. It builds one device named `id`, exposes per-field sysfs attributes only for DMI strings that exist on the current machine, and generates a `modalias` string used by udev/hwdb matching and device uevents.

## Important APIs and Data Structures
- `struct dmi_device_attribute`: wraps `struct device_attribute` with an integer DMI field selector.
- `sys_dmi_field_show()`: generic sysfs show callback that fetches a field through `dmi_get_system_info(field)` and emits it with a trailing newline.
- Macro-generated attributes via `DEFINE_DMI_ATTR_WITH_SHOW(...)` cover BIOS, system, board, product, and chassis fields, with sensitive serial/UUID attributes restricted to mode `0400`.
- `ascii_filter()`: strips spaces, control characters, non-ASCII bytes, and `:` from strings before they are embedded into the modalias.
- `get_modalias()`: constructs the canonical `dmi:...:` modalias from an ordered field table. The comment notes that new fields must only be appended to preserve existing userspace matching behavior.
- `dmi_dev_uevent()`: injects `MODALIAS=` into uevents using the same generated string.
- `dmi_class` and the singleton `dmi_dev` define the sysfs class/device container.

## Control Flow
At boot, `arch_initcall(dmi_id_init)` runs early:
1. Abort with `-ENODEV` if `dmi_available` is false.
2. Build `sys_dmi_attributes[]` dynamically in `dmi_id_init_attr_table()` by checking each potential field with `dmi_get_system_info()`.
3. Register the `dmi` class.
4. Allocate the singleton device, name it `id`, attach the attribute group, and call `device_register()`.

At runtime, userspace reads individual attributes through `sys_dmi_field_show()`, which dereferences the field number embedded in the attribute wrapper and formats the returned DMI string. Reading `modalias` calls `sys_dmi_modalias_show()`, which delegates to `get_modalias()`. Uevents for the device also call `dmi_dev_uevent()` to append the same modalias into the environment buffer.

Cleanup is implicit in device/class lifetime management: `dmi_dev_release()` frees the device object when its reference count reaches zero. Failure paths in `dmi_id_init()` unwind with `put_device()` and `class_unregister()`.

## Dependencies
- Kernel DMI layer: `dmi_available` and `dmi_get_system_info()`.
- Device/class core, sysfs attribute helpers, slab allocation, and standard module/init headers.
- The implementation assumes DMI string indices like `DMI_BIOS_VENDOR`, `DMI_PRODUCT_UUID`, and `DMI_STRING_MAX` from `<linux/dmi.h>`.

## Integration Points
- Exposes a stable userspace interface consumed by tools that inspect `/sys/class/dmi/id/*`.
- The modalias output feeds udev/hwdb matching, so field ordering and filtering rules are part of an external contract.
- This file is complementary to `dmi-sysfs.c`: `dmi-id.c` exports curated identity strings, while `dmi-sysfs.c` exports full raw DMI entry tables.

## Risks
- `sys_dmi_field_show()` assumes `dmi_get_system_info(field)` is non-NULL for exported attributes; that is safe only because the attribute table is filtered during init.
- Modalias compatibility is sensitive to field ordering. Reordering or inserting fields in the middle can break userspace match databases.
- `ascii_filter()` deliberately drops some characters, which is correct for modalias safety but may surprise anyone expecting a literal round-trip from firmware strings.
- The singleton `dmi_dev` model is simple, but any init failure before `device_register()` must be unwound carefully to avoid leaks.

## Test/Build Signals
- Build signal is straightforward kernel compilation with DMI support.
- Runtime signals are the presence of `/sys/class/dmi/id` attributes corresponding only to available SMBIOS fields, plus a readable `modalias`.
- Boot logs are usually quiet; failures surface as missing sysfs nodes or initcall errors.
- Sensitive fields have stricter file modes (`0400`), which is a visible runtime contract worth checking in system tests.
