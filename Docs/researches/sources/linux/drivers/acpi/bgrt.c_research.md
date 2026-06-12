# Research: sources/linux/drivers/acpi/bgrt.c

## Purpose
Publishes ACPI BGRT boot graphic information to sysfs by mapping the firmware-provided bitmap and exposing metadata such as version, status, image type, and placement offsets.

## Important APIs/Data Structures
- Global state: `bgrt_image` stores the mapped bitmap, `bgrt_kobj` is the sysfs anchor under the ACPI kobject.
- `BGRT_SHOW(...)` macro generates read-only attribute callbacks for `version`, `status`, `type`, `xoffset`, and `yoffset`.
- `BIN_ATTR_SIMPLE_RO(image)` exposes the boot image as a binary sysfs file.
- `acpi_parse_bgrt()`: hands the ACPI table to `efi_bgrt_init()` for common parsing.
- `bgrt_init()`: maps the image, initializes sysfs state, and creates the attribute group.

## Control Flow
ACPI table parsing starts earlier through `acpi_parse_bgrt()`, which delegates to `efi_bgrt_init()` and populates shared BGRT globals such as `bgrt_tab` and `bgrt_image_size`. Later, `bgrt_init()` runs at `device_initcall` time. If firmware did not provide an image address, it exits with `-ENODEV`.

When an address exists, `bgrt_init()` maps the image with `memremap()`, attaches the mapped buffer and size to the binary attribute, creates `/sys/firmware/acpi/bgrt`, and installs the metadata and image attributes. On any failure after mapping, it unwinds by dropping the kobject and unmapping memory.

## Dependencies
- EFI BGRT support via `<linux/efi-bgrt.h>` and shared BGRT globals.
- ACPI sysfs root `acpi_kobj`, defined elsewhere in ACPI core init.
- Kernel kobject/sysfs and binary-attribute infrastructure.
- `memremap()`/`memunmap()` for mapping the firmware image buffer.

## Integration Points
- Creates a child kobject named `bgrt` under the ACPI firmware sysfs hierarchy.
- Depends on ACPI core initialization to provide `acpi_kobj`.
- Uses the common EFI BGRT parser instead of parsing the ACPI table locally.

## Risks
- The code assumes BGRT parser state and image size are valid if `image_address` is set; corrupted firmware tables could still lead to unusable or misleading sysfs output.
- There is no explicit teardown path here because this is boot-time firmware exposure, so resource lifetime relies on init-time permanence.
- Userspace may treat BGRT presence as a stable signal, but the driver only mirrors what firmware exposed and does not validate image semantics beyond successful mapping.

## Test/Build Signals
- Built as part of ACPI firmware support; runtime activation depends on the presence of a valid BGRT table.
- `pr_notice("Ignoring BGRT: failed to map image memory")` is the main failure signal.
- Successful operation is visible through `/sys/firmware/acpi/bgrt/` attributes and the binary `image` file.
