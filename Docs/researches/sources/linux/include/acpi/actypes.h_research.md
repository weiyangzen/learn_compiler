# Research: sources/linux/include/acpi/actypes.h

## Purpose
Defines common ACPICA scalar types, address types, limits, synchronization handle aliases, owner IDs, status/event constants, object descriptors, and utility macros shared across the ACPI subsystem.

## Important APIs/Data Structures
Important definitions include `acpi_size`, `acpi_io_address`, `acpi_physical_address`, `acpi_native_int`, `acpi_thread_id`, `acpi_handle`, lock/semaphore aliases, status and event typedefs, `union acpi_object`, `struct acpi_buffer`, `struct acpi_object_list`, notification constants, and owner-ID helpers.

## Control Flow
Compile-time branches choose 32-bit or 64-bit type widths from `ACPI_MACHINE_WIDTH`, optionally reduce physical addresses with `ACPI_32BIT_PHYSICAL_ADDRESS`, and map mutex operations to semaphores when configured.

## Dependencies
Requires a platform/compiler header to define `ACPI_MACHINE_WIDTH`, `COMPILER_DEPENDENT_UINT64`, and related environment macros before inclusion.

## Integration Points
Every ACPICA table parser, namespace object, OS-services layer, and Linux ACPI driver uses these canonical types to share ABI and API contracts.

## Risks
Incorrect machine width or integer type setup corrupts pointer, address, and table layout assumptions. Synchronization typedef overrides must match the host OS implementation.

## Test/Build Signals
A missing or invalid `ACPI_MACHINE_WIDTH` is a hard compile failure. Broader signals are successful ACPICA builds on 32-bit and 64-bit targets and correct ACPI table/object decoding at boot.
