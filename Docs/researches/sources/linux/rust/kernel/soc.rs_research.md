# Research: sources/linux/rust/kernel/soc.rs

## Purpose

This file wraps Linux SoC device registration for Rust. It lets Rust code build `soc_device_attribute` data from owned C strings and receive an RAII registration handle that unregisters automatically.

## Important APIs and Data Structures

`Attributes` holds optional `CString` fields for machine, family, revision, serial number, and SoC ID. `BuiltAttributes` stores the backing `Attributes` plus an `Opaque<bindings::soc_device_attribute>` containing raw pointers into those strings. `Registration` pins the built attributes and stores a non-null `soc_device` pointer.

## Control Flow

`Attributes::build` converts optional `CString` values to raw C pointers and stores the original strings beside the C struct so the pointers remain valid. `Registration::new` pin-initializes `attr`, calls `soc_device_register`, checks the returned pointer, and stores it. `PinnedDrop` calls `soc_device_unregister`.

## Dependencies

The module depends on `bindings`, `error::from_err_ptr`, the kernel `CString` type, `Opaque`, pin initialization, and `NonNull`.

## Integration Points

Platform and SoC drivers can construct `Attributes` during probe and keep a pinned `Registration` in driver state. The resulting SoC device exports attributes through sysfs and can be used by other drivers through the C SoC infrastructure.

## Risks

Raw C fields point into the owned `CString` buffers, so moving or dropping backing attributes while the device is registered would be invalid; pinning and RAII enforce this. The wrapper currently does not expose custom attributes or `soc_device_match` integration.

## Test and Build Signals

There are no local tests. Build signal comes from pin initialization correctness, non-null validation, and generated `sys_soc.h` bindings.
