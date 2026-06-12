# Research: sources/linux/rust/kernel/acpi.rs

## Purpose
This Rust module provides ACPI device ID abstractions for Rust kernel drivers. It wraps the raw `acpi_device_id` C structure and supplies a macro for defining module device tables.

## Important APIs/Data Structures
`DeviceId` is a transparent wrapper around `bindings::acpi_device_id`. It implements `RawDeviceId` and `RawDeviceIdIndex`, using `DRIVER_DATA_OFFSET` to access `driver_data`. `DeviceId::new()` constructs an ID from a static `CStr`, enforcing the 16-byte ACPI ID limit at build time. `IdTable<T>` is the ACPI-flavored device ID table trait object. The `acpi_device_table!` macro creates an `IdArray` and emits a module alias table.

## Control Flow
Construction is const-time: `DeviceId::new()` copies the nul-terminated ID bytes into a zeroed raw ACPI struct and uses `build_assert!` to reject overlong IDs. Runtime matching is delegated to generic device ID infrastructure through the raw wrapper traits.

## Dependencies
It depends on `bindings`, `device_id::{RawDeviceId, RawDeviceIdIndex}`, `prelude::*`, `CStr`, `build_assert!`, `pin_init::zeroed()`, and the module device table macro infrastructure.

## Integration Points
Rust ACPI drivers use this module to declare supported ACPI IDs and module aliases that modpost can see. The raw layout must match C `struct acpi_device_id` so the driver core and module loader can match devices correctly.

## Risks
The 16-byte ACPI ID copy must include the terminating nul and reject overflow. The transparent wrapper relies on raw layout equivalence with C. Incorrect `driver_data` offset would break table indexing and per-ID data lookup.

## Test/Build Signals
Build signals include Rust drivers compiling `acpi_device_table!` declarations and modpost observing the generated ACPI module table alias. Negative coverage should include overlong ID literals that fail at compile time.
