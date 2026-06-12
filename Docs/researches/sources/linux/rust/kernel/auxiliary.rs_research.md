# Research: sources/linux/rust/kernel/auxiliary.rs

## Purpose

This file implements Rust abstractions for Linux auxiliary bus drivers and auxiliary device registration. It wraps `struct auxiliary_driver`, `struct auxiliary_device_id`, and `struct auxiliary_device`, and exposes driver registration, ID tables, device references, and devres-backed device creation.

## Important APIs/data structures

- `Adapter<T: Driver>` adapts a Rust `Driver` implementation to generic `driver::RegistrationOps` and `driver::DriverLayout`.
- `module_auxiliary_driver!` declares a module containing one auxiliary driver through the generic module driver macro.
- `DeviceId` is a transparent wrapper over `bindings::auxiliary_device_id`; `DeviceId::new` builds `modname.name` IDs at compile time.
- `auxiliary_device_table!` creates a `device_id::IdArray` and modpost alias table.
- `Driver` defines associated `IdInfo`, `ID_TABLE`, `probe`, and optional `unbind`.
- `Device<Ctx>` wraps `struct auxiliary_device` with kernel device context typing and exposes `id()` and parent access.
- `Registration` owns a registered auxiliary device and unregisters/uninitializes it on drop.

## Control flow

Driver registration fills C driver fields (`name`, `probe`, `remove`, `id_table`) and calls `__auxiliary_driver_register`; unregister calls `auxiliary_driver_unregister`. The C probe callback casts the raw auxiliary device to `Device<CoreInternal>`, maps the raw ID to `DeviceId`, finds per-ID info from the table, runs `T::probe`, and stores the pinned driver data in `drvdata`. The remove callback retrieves that stored data and invokes `T::unbind`.

Auxiliary device registration allocates a zeroed `auxiliary_device`, initializes parent/name/id/release, calls `auxiliary_device_init`, leaks the box so C owns the device lifetime, then calls `__auxiliary_device_add`. Failure after init uninitializes the device. `Registration::drop` deletes and uninitializes the device; `Device::release` converts the leaked box back and frees memory when the device refcount reaches zero.

## Dependencies

The file depends on `bindings`, `device`, `device_id`, `driver`, `devres::Devres`, `Opaque`, `KBox`, pin-init traits/macros, `ThisModule`, `container_of!`, and error conversion helpers. It integrates with `AlwaysRefCounted` by delegating to `get_device` and `put_device`.

## Integration points

It plugs into the generic Rust driver-registration framework through `driver::RegistrationOps` and `module_driver!`. `Device<Ctx>` implements `device::AsBusDevice`, context deref/`ARef` helpers, and `AsRef<device::Device<Ctx>>`, making auxiliary devices usable wherever generic device APIs are expected. `Registration::new` returns `PinInit<Devres<Self>>`, tying child auxiliary device lifetime to a bound parent device.

## Risks

The `DeviceId::new` constructor assumes the combined module and device names fit in the fixed C `name` buffer; bounds are not explicitly checked in the visible loop. Probe/remove safety depends on the bus invoking callbacks with live pointers and only calling remove after successful probe. Device allocation intentionally leaks into C lifetime management, so release callback correctness is critical. Parent access uses assumptions that auxiliary devices always have a parent and that bound devices have bound parents.

## Test/build signals

There are no local tests. Compile-time signals come from trait implementations and macro expansion. Runtime correctness depends on auxiliary bus registration paths and devres cleanup. The file contains doc-level API descriptions but no executable examples.
