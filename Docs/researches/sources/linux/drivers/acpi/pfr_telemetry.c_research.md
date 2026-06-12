# Research: sources/linux/drivers/acpi/pfr_telemetry.c

## Purpose
Implements the ACPI Platform Firmware Runtime Telemetry userspace interface. It exposes firmware telemetry logs through a miscdevice backed by `_DSM` methods and mmap of firmware-provided physical buffers.

## Important APIs/Data Structures
`struct pfrt_log_device` stores device index, current `struct pfrt_log_info`, parent device, and the registered miscdevice. Core operations are `get_pfrt_log_data_info()`, `set_pfrt_log_level()`, `get_pfrt_log_level()`, `pfrt_log_ioctl()`, and `pfrt_log_mmap()`.

## Control Flow
`acpi_pfrt_log_probe()` validates an ACPI handle and `_DSM`, allocates an IDA index, creates names like `pfrtN` / `acpi_pfr_telemetryN`, and registers a miscdevice. Ioctls either update cached log metadata and call the appropriate `_DSM` function, or fetch a structured package describing telemetry buffer location and status. `mmap()` re-queries that package, validates the returned physical address and buffer size, and maps the telemetry region noncached into userspace.

## Dependencies
Depends on ACPI `_DSM` with the hard-coded telemetry GUID, the `uapi/linux/pfrut.h` ABI, miscdevice registration, and memory-mapping helpers such as `io_remap_pfn_range()`. Uses IDA for per-instance naming.

## Integration Points
Binds to ACPI ID `INTC1081` as a platform driver and exposes a character device to user space rather than in-kernel consumers. The firmware contract is completely package-based, so package element count/type checks are part of the driver boundary.

## Risks
The driver trusts firmware-provided physical ranges after page-alignment checks; a bad `_DSM` implementation can cause unusable or unsafe mappings. Status/error handling is mostly surfaced as `-EINVAL`/`-EBUSY`, so debugging depends on firmware cooperation and dynamic debug logs.

## Test/Build Signals
Successful probe yields a miscdevice node and working `PFRT_LOG_IOC_*` ioctls. Negative signals are probe rejection on missing `_DSM`, ioctl failures on malformed packages, or `mmap()` failing due to zero/non-page-aligned firmware buffer addresses.
