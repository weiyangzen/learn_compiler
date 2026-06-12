# Research: sources/linux/drivers/acpi/arm64/mpam.c

## Purpose
This file parses the ACPI MPAM table on arm64 and creates one `mpam_msc` platform device per usable MSC entry, while also exposing helpers for decoding the resource inventory controlled by an MSC.

## Important APIs/data structures
- `acpi_mpam_parse_resources()` is the exported helper that walks MSC resource nodes and maps them into `mpam_ris_create()` calls.
- `acpi_mpam_parse_msc()` constructs platform devices, resources, software-node properties, and embedded table data for one MSC.
- `acpi_mpam_count_msc()` counts usable MSC records independently of platform-device creation.

## Control flow
- `subsys_initcall_sync(acpi_mpam_parse)` runs after ACPI device creation and after PCC mailbox initialization is expected to exist.
- `acpi_mpam_parse()` exits if ACPI is disabled or the system reports no MPAM support, fetches the MPAM table, validates revision, then walks each variable-length MSC node.
- Reserved bits or zero `mmio_size` disable an MSC; otherwise `acpi_mpam_parse_msc()` builds resources for MMIO or PCC interfaces, adds interrupts, attaches optional ACPI companion/device links, publishes software-node properties like `pcc-channel`, `arm,not-ready-us`, and `cpu_affinity`, copies the raw MSC blob as platform data, and registers the device.
- `acpi_mpam_parse_resources()` later walks the copied MSC blob to create RIS descriptions for cache or memory targets.

## Dependencies
- Depends on ACPI MPAM structures, arm MPAM core APIs, NUMA helpers, cache-ID lookup, software-node property APIs, PCC/channel conventions, and platform devices.

## Integration points
- Produces `mpam_msc` platform devices for downstream MPAM drivers.
- Couples ACPI-table parsing with runtime RIS construction through copied platform data.
- Uses ACPI namespace lookups and device links to tie MSCs to processor or processor-container power-management objects where possible.

## Risks
- A single malformed MSC entry can stop parsing with `-EINVAL`.
- Reserved bits intentionally render MPAM unusable because safe global PARTID/PMG ranges cannot be inferred.
- Interrupt affinity partitioning is explicitly unsupported and logged once.

## Test/build signals
- Build inclusion depends on `CONFIG_ACPI_MPAM`.
- Runtime signals include debug/error logs for unknown interface types, malformed table bounds, invalid cache references, and creation of `mpam_msc` devices.
