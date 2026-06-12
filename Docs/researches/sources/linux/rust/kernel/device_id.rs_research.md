# Research: sources/linux/rust/kernel/device_id.rs

## Purpose
`device_id.rs` supplies generic, zero-terminated device ID table infrastructure for Rust bus and subsystem drivers.

## Important APIs/data structures
- Unsafe trait `RawDeviceId` links a Rust ID type to a layout-compatible C raw ID type.
- Unsafe trait `RawDeviceIdIndex` marks IDs with a pointer-sized index/data field and exposes its byte offset.
- `RawIdArray<T, N>` stores `N` raw IDs plus a zeroed sentinel.
- `IdArray<T, U, N>` stores raw IDs and parallel driver-specific info values.
- Trait `IdTable<T, U>` erases the const length and exposes raw ID and info lookup.
- Macro `module_device_table!` emits a modpost-visible device table alias.

## Control flow
`IdArray::build` transmute-copies each Rust ID into raw C storage, optionally writes the per-entry index into the raw ID's driver-data field, moves the associated info into the parallel array, and appends a zeroed sentinel. Bus adapters later pass `raw_ids().as_ptr()` to C matching helpers and recover Rust info by index.

## Dependencies
- `MaybeUninit` is used for const-compatible array construction.
- Bus-specific ID types must implement `RawDeviceId` and optionally `RawDeviceIdIndex`.
- `driver.rs` adapters use `IdTable` to get ACPI/OF match metadata.

## Integration points
- Platform, PCI, ACPI, OF, and other bus abstractions can share this machinery for static ID tables.
- `module_device_table!` integrates Rust static tables with Linux module alias generation.
- `Adapter::acpi_id_info` and `Adapter::of_id_info` depend on index lookup in the table info array.

## Risks
- `RawDeviceId` layout compatibility is unsafe and must be exact.
- `RawDeviceIdIndex::DRIVER_DATA_OFFSET` must point to a correctly sized field or const writes corrupt raw IDs.
- `IdTable::id` and `info` do not bounds-check beyond Rust slice indexing; callers must trust match-provided indices.
- The sentinel relies on a zeroed raw ID being valid as the C terminator for the bus.

## Test/build signals
- Compile-time construction of ID arrays validates const functions and table sizes.
- Modpost/module alias tests validate `module_device_table!` output.
- Bus match tests should confirm the C raw ID index maps back to the intended `IdInfo`.
