# Research: sources/linux/rust/kernel/faux.rs

## Purpose
This file provides a small Rust RAII abstraction for the Linux faux bus. It lets Rust kernel modules create a synthetic `faux_device` and automatically unregister it when the registration object is dropped.

## Important APIs and Data Structures
- `pub struct Registration(NonNull<bindings::faux_device>)` owns an initialized and registered faux device.
- `Registration::new(name, parent)` calls `faux_device_create` with an optional parent `Device`.
- `Registration::as_raw` returns the raw `faux_device` pointer for internal use.
- `impl AsRef<device::Device> for Registration` exposes the embedded `struct device`.
- `Drop` calls `faux_device_destroy`.
- `Send` and `Sync` are implemented because the device core handles synchronization and Rust ownership prevents double-destroy.

## Control Flow
Construction passes the C string name, optional parent device pointer, and null ops to `faux_device_create`. A null return becomes `ENODEV`; otherwise the non-null pointer is stored. Consumers can borrow the embedded `Device` through `AsRef`. Drop unconditionally destroys the registered faux device.

## Dependencies
The module depends on `bindings::faux_device_create`, `bindings::faux_device_destroy`, the Rust `device` wrapper, `CStr`, `Result`, and errno constants from the prelude.

## Integration Points
Rust drivers or test-style modules can use this to create a device object without a physical bus. It integrates with generic device APIs by exposing `AsRef<Device>`, so downstream code can attach resources or use device-managed helpers as if it had a normal kernel device.

## Risks
The abstraction assumes `faux_device_create` either copies the name or otherwise follows the documented lifetime. Parent lifetime is delegated to the C API's device reference handling. Because ops are null, this wrapper is suitable only for simple faux devices that do not need custom operations. Misuse of the raw pointer is contained because it remains private.

## Test/Build Signals
The file has no local tests. Build signals are successful linking against `include/linux/device/faux.h` bindings and type-checking of the `AsRef<Device>` conversion. Runtime confidence comes from RAII drop symmetry around create/destroy.
