# Research: sources/linux/include/linux/acpi_dma.h

## Purpose
This header defines ACPI DMA controller registration and slave-channel lookup helpers, mirroring device-tree DMA concepts for ACPI-described systems.

## Important APIs/Data Structures
`struct acpi_dma_spec` describes a requested channel/request line and controller device. `struct acpi_dma` represents a registered controller and translation callback. `struct acpi_dma_filter_info` pairs DMA capability masks with filter callbacks. APIs register/free controllers and request channels by index or name.

## Control Flow
DMA controller drivers register an ACPI translation callback. Client drivers request a slave channel from ACPI resource data; the core builds an `acpi_dma_spec` and calls the controller's xlate callback. Disabled builds return `-ENODEV` or `ERR_PTR(-ENODEV)`.

## Dependencies
It depends on DMAengine types, device objects, list heads, error pointers, and `CONFIG_DMA_ACPI`.

## Integration Points
ACPI platform drivers and DMAengine controllers use this API to bind firmware DMA resources to Linux `dma_chan` objects.

## Risks
Callback data and request-line ranges must match firmware tables. Disabled stubs require callers to handle error pointers. Incorrect channel lookup can bind devices to the wrong DMA request line.

## Test/Build Signals
Signals include DMA ACPI enabled/disabled builds, controller registration/unregistration tests, and client channel request success/failure from ACPI-described devices.
