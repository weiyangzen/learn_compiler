# Research: sources/linux/rust/kernel/i2c.rs

## Purpose
This file implements Rust abstractions for the I2C subsystem: device ID tables, driver registration callbacks, adapter/client wrappers, board info construction, and manual client registration.

## Important APIs and Data Structures
- `pub struct DeviceId(bindings::i2c_device_id)` builds legacy I2C IDs with a 20-byte name limit.
- `pub type IdTable<T>` aliases the generic device-id table for I2C IDs.
- `i2c_device_table!` creates an ID array plus modpost module alias.
- `pub struct Adapter<T: Driver>` adapts a Rust `Driver` to `bindings::i2c_driver`.
- `module_i2c_driver!` declares a module exposing one I2C driver.
- `pub trait Driver` defines `IdInfo`, optional I2C/OF/ACPI tables, `probe`, optional `shutdown`, and optional `unbind`.
- `pub struct I2cAdapter<Ctx>` and `pub struct I2cClient<Ctx>` transparently wrap C adapter/client structures with device context typing.
- `pub struct I2cBoardInfo` const-builds manual client creation data.
- `pub struct Registration` owns a manually created `i2c_client` and unregisters it on drop.

## Control Flow
Driver registration fills an `i2c_driver` with name, callback pointers, and ID table pointers, then calls `i2c_register_driver`. Probe casts the raw client to `I2cClient<CoreInternal>`, finds match info from I2C or generic OF/ACPI matching, runs `T::probe`, and stores the resulting pinned driver data in device drvdata. Remove and shutdown borrow that stored driver data and call `T::unbind` or `T::shutdown`. Manual client registration calls `i2c_new_client_device`, decodes error pointers, checks null, and unregisters on drop.

## Dependencies
The file depends on ACPI, OF, generic device and driver infrastructure, device-id helpers, devres, `ARef`/`AlwaysRefCounted`, `Opaque`, `container_of!`, `from_result`, `from_err_ptr`, and numerous I2C C bindings.

## Integration Points
Rust I2C drivers implement `i2c::Driver` and use `module_i2c_driver!`. Device matching integrates with legacy I2C IDs, device tree, and ACPI tables. `I2cClient` implements `AsBusDevice`, `AsRef<Device>`, device-context deref, and `TryFrom<&Device>`, so it plugs into generic device APIs. Manual registrations are wrapped in `Devres` for parent-device lifetime management.

## Risks
Callback casts rely on C passing valid `struct i2c_client` pointers. Probe must successfully store drvdata before remove/shutdown callbacks borrow it. ID strings and board-info types are compile-time limited to 20 bytes including NUL. `I2cAdapter::get` assumes adapter indices identify live adapters and balances refs through `i2c_put_adapter`. Manual client lifetime is tied to devres parent use.

## Test/Build Signals
Documentation examples exercise table macros and driver trait shape. Build-time assertions require at least one match table for registration and enforce string length. Binding-level build signals include offsets for embedded `device`/`driver` fields and availability of I2C C APIs.
