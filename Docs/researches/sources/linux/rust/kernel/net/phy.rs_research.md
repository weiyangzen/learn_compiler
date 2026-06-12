# Research: sources/linux/rust/kernel/net/phy.rs

## Purpose
This file provides Rust abstractions for Linux PHY drivers. It wraps `struct phy_device`, creates `struct phy_driver` vtables from Rust traits, registers driver arrays, and defines the `module_phy_driver!` macro.

## Important APIs/data structures
`Device` wraps `bindings::phy_device` and exposes PHY state, link/autoneg state, speed/duplex setters, register access, and common genphy helpers. `DeviceState`, `DuplexMode`, and `flags` model PHY state and driver flags. `Driver` is the Rust trait for PHY callbacks. `DriverVTable` stores a raw `phy_driver`. `Registration` owns registered PHY drivers. `DeviceId` wraps `mdio_device_id` and supports exact, model, vendor, and custom masks.

## Control flow
`create_phy_driver<T>` builds a static C vtable with callback pointers selected by `#[vtable]` `HAS_*` constants. Each adapter callback receives a `phy_device`, constructs `&mut Device` or `&Device` under PHYLIB's locking guarantees, calls the Rust trait method, and maps `Result` to C errno. `Registration::register` calls `phy_drivers_register`, and `Drop` unregisters the array. `module_phy_driver!` generates a module type, static driver array, registration in `Module::init`, and MDIO device table.

## Dependencies
The file depends on PHY C bindings, `device_id::RawDeviceId`, `error::{to_result, from_result}`, `Opaque`, `ThisModule`, `module!`, `module_device_table!`, and the sibling `reg` module.

## Integration points
PHY driver crates implement `phy::Driver`, define IDs, and invoke `module_phy_driver!`. The `Device` wrapper also implements `AsRef<kernel::device::Device>` for integration with generic device APIs.

## Risks
The wrapper relies heavily on PHYLIB callback serialization. `Device::from_raw` is unsafe and valid only in callback contexts where the C core guarantees access. Bitfield offsets for link and autoneg state are manually encoded pending better bindgen support. Empty driver arrays are rejected.

## Test/build signals
Doctest examples show macro usage and expansion. Build signals include generated vtable constants, PHY binding field names, MDIO device table generation, and cfg exposure through `net.rs`.
