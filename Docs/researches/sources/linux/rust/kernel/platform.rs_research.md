# Research: sources/linux/rust/kernel/platform.rs

## Purpose

This file provides Rust platform-bus driver support. It adapts Rust `Driver` implementations to `struct platform_driver`, handles OF/ACPI match tables, wraps `struct platform_device`, and exposes memory-resource and IRQ helpers.

## Important APIs/Data Structures

`Adapter<T: Driver>` implements shared driver registration for `bindings::platform_driver`. `Driver` defines `IdInfo`, optional `OF_ID_TABLE` and `ACPI_ID_TABLE`, required `probe`, and optional `unbind`.

`Device<Ctx>` transparently wraps `platform_device`. It provides `resource_by_index`, `resource_by_name`, `io_request_by_index`, `io_request_by_name`, IRQ lookup by index/name, optional IRQ lookup variants, and generated helpers to create `irq::Registration` and `irq::ThreadedRegistration`. It implements bus-device conversion, context deref, `AlwaysRefCounted`, DMA device support for core context, and generic `device::Device` conversion.

## Control Flow

Registration collects raw OF and ACPI table pointers, fills `platform_driver` fields, and calls `__platform_driver_register`. Probe callbacks cast the C pointer into `Device<CoreInternal>`, find optional ID info through the shared driver adapter, call `T::probe`, and store pinned driver data. Remove callbacks borrow stored driver data and call `T::unbind`.

Resource helpers call `platform_get_resource` or `_byname` and wrap non-null results as `Resource`. Bound-device methods create `IoRequest` values from those resources. IRQ helpers call the platform IRQ C APIs, convert negative errno returns into `Error`, and wrap valid IRQ numbers as common `IrqRequest` values before constructing registrations.

## Dependencies

The file depends on ACPI and OF ID abstractions, `bindings`, `container_of!`, `device` context APIs, shared `driver` traits, `io::{Resource, IoRequest}`, `irq`, `Opaque`, `ThisModule`, and refcount helpers.

## Integration Points

Drivers use `module_platform_driver!` to register. `pwm.rs` builds on this with `module_pwm_platform_driver!`. Resource and IRQ APIs connect platform devices to the generic Rust I/O and IRQ subsystems. OF and ACPI tables connect to module alias generation and runtime ID matching.

## Risks

Callback casts rely on platform core passing valid `platform_device` pointers. `drvdata_borrow` in remove assumes probe stored driver data successfully. `TryFrom<&device::Device>` depends on `dev_is_platform` and C embedding layout. Optional IRQ functions still return an error for negative values, so callers must distinguish missing optional IRQs by errno policy. Refcounting uses `get_device` and `platform_device_put`, requiring correct ownership boundaries.

## Test/Build Signals

Rustdoc examples cover OF/ACPI table declaration and a minimal platform driver. Build-time layout checks use `offset_of!`. Runtime errors come from platform registration, IRQ acquisition, and resource absence. No local KUnit tests appear.
