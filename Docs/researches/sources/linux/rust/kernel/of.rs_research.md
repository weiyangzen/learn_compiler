# Research: sources/linux/rust/kernel/of.rs

## Purpose

This file provides the Rust Open Firmware / Device Tree device-id abstraction used by Rust bus drivers. It gives drivers a const way to describe `compatible` strings and emits the module-device-table metadata needed by kernel tooling.

## Important APIs/Data Structures

`IdTable<T>` aliases the generic `kernel::device_id::IdTable<DeviceId, T>`. `DeviceId` is a transparent wrapper over `bindings::of_device_id`. It implements `RawDeviceId` to expose the raw C layout and `RawDeviceIdIndex` to retrieve per-entry Rust metadata through the C `data` field.

`DeviceId::new(compatible: &'static CStr)` builds a zeroed C `of_device_id` and copies the null-terminated compatible string into its fixed `compatible` buffer. The `of_device_table!` macro creates an `IdArray` and emits `module_device_table!("of", ...)`.

## Control Flow

Driver code declares a static table with `of_device_table!`. The macro wraps caller-provided `(DeviceId, info)` pairs in the shared device-id infrastructure. At probe time, platform driver adapter code can consult the generic ID-table adapter and map the matched C table entry back to Rust `IdInfo` using `DeviceId::index`.

## Dependencies

The file depends on `bindings::of_device_id`, `device_id::{RawDeviceId, RawDeviceIdIndex}`, `CStr`, and the shared `module_device_table!` macro. It has no direct device-tree parsing logic and no runtime OF calls.

## Integration Points

The main consumer in this subset is `platform.rs`, whose `Driver::OF_ID_TABLE` accepts `Option<of::IdTable<Self::IdInfo>>` and installs the raw table into `platform_driver.driver.of_match_table`. The table metadata also integrates with modpost/module alias generation.

## Risks

`DeviceId::new` manually copies bytes into the C fixed-size buffer without an explicit source length check in this file; it relies on valid compatible strings fitting the kernel structure. The `RawDeviceIdIndex` offset must remain synchronized with the generated C binding layout. The zero-initialization of `of_device_id` is assumed valid for all fields.

## Test/Build Signals

Build-time signals are primarily const-evaluation and C-layout checks through `offset_of!`. The macro path is exercised by platform-driver examples using `of_device_table!`. There are no local runtime tests or KUnit tests.
