# Research: sources/linux/drivers/acpi/arm64/apmt.c

## Purpose
This file parses the ARM APMT ACPI table and turns each APMT node into a platform device for architectural PMU support.

## Important APIs/data structures
- `apmt_table` retains the mapped APMT table for runtime node references.
- `apmt_init_resources()` derives up to two MMIO resources plus one optional overflow IRQ from an `acpi_apmt_node`.
- `apmt_add_platform_device()` and `apmt_init_platform_devices()` perform per-node platform-device creation.

## Control flow
- `acpi_apmt_init()` obtains `ACPI_SIG_APMT` and keeps the table mapping because node pointers are stored as platform data.
- `apmt_init_platform_devices()` walks the variable-length node list from the end of the table header to `header.length`.
- Each node gets a static ACPI fwnode, a platform device named `arm-cs-arch-pmu`, duplicated resources, a copied node pointer in platform data, and the fwnode attached before `platform_device_add()`.
- On platform-device initialization failure, the init path logs and releases the table mapping.

## Dependencies
- Depends on ACPI table parsing, GSI registration, fwnode allocation, and platform-device APIs.

## Integration points
- Invoked from `acpi_arch_init()` when `CONFIG_ACPI_APMT` is enabled.
- Supplies PMU driver instances with both resources and the original APMT node pointer.

## Risks
- The table walk trusts `node->length`; malformed firmware can stop device creation early.
- If GSI registration fails, the device still comes up without the interrupt resource.
- The implementation intentionally keeps the table mapping alive, so consumers rely on that lifetime decision.

## Test/build signals
- Runtime evidence is successful creation of `arm-cs-arch-pmu` platform devices.
- Bring-up issues are logged as APMT table fetch failures, GSI registration warnings, or `Failed to initialize APMT platform devices`.
