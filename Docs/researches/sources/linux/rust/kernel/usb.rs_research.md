# Research: sources/linux/rust/kernel/usb.rs

## Purpose
This file provides Rust abstractions for registering USB drivers and wrapping USB interfaces/devices. It adapts the kernel driver framework to `struct usb_driver` and exposes typed USB device ID tables.

## Important APIs/data structures
`Adapter<T: Driver>` implements generic driver registration traits for USB. `DeviceId` transparently wraps `bindings::usb_device_id` and provides constructors matching C USB ID macros. `IdTable<T>` is the USB device-id table type. `Driver` defines associated `IdInfo`, `ID_TABLE`, `probe`, and `disconnect`. `Interface<Ctx>` and private `Device<Ctx>` wrap `usb_interface` and `usb_device`.

## Control flow
Registration fills `usb_driver` fields for name, probe, disconnect, and ID table, then calls `usb_register_driver`. Unregistration calls `usb_deregister`. The probe callback casts the interface and ID pointers, looks up per-ID info by index, calls `T::probe`, and stores returned pinned driver data in the device. Disconnect retrieves stored driver data and calls `T::disconnect`.

## Dependencies
The file depends on the generic device and driver frameworks, device-id table helpers, `AlwaysRefCounted`, `Opaque`, module metadata, USB bindings, `PinInit`, and C/Rust error conversion helpers.

## Integration points
`usb_device_table!` creates ID arrays and module alias metadata for modpost. `module_usb_driver!` expands to the generic module-driver registration path using `Adapter<T>`. `Interface` implements bus-device and device-context conversions so code can access both generic `device::Device` and USB `Device`.

## Risks
Probe and disconnect callbacks rely on USB core passing valid pointers and calling disconnect only after successful probe data storage. `DeviceId` constructors zero unused C fields with `MaybeUninit::zeroed().assume_init()`, relying on all-zero validity for those fields. Driver data type consistency is enforced by the framework but unsafe retrieval in disconnect assumes `set_drvdata` succeeded.

## Test/build signals
The example shows a minimal USB driver with an ID table. Build requires USB registration symbols, device-id modpost support, driver-data storage, and reference-counting bindings for interfaces/devices. Runtime tests should cover probe failure, successful bind/unbind, and ID info lookup.
