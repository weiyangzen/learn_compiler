# Research: sources/linux/rust/kernel/device.rs

## Purpose
`device.rs` provides the Rust abstraction for Linux `struct device`, including reference ownership, typed driver data, firmware node access, device-context type states, bus-device conversion helpers, and device-prefixed logging macros.

## Important APIs/data structures
- `Device<Ctx = Normal>` is a transparent wrapper around `bindings::device`.
- Context markers `Normal`, `Bound`, `Core`, and `CoreInternal` encode where a device reference is valid.
- `Device::get_device`, `from_raw`, `as_bound`, `name`, `fwnode`, and printing methods expose common device operations.
- `Device<CoreInternal>::set_drvdata`, `drvdata_obtain`, and `drvdata_borrow` manage typed driver private data.
- `Device<Bound>::drvdata` validates stored `TypeId` before returning pinned driver data.
- `AsBusDevice` and context macros help bus-specific wrappers derive from embedded `struct device`.

## Control flow
Bus callbacks can create `Device<CoreInternal>` or `Device<Core>` references. The context deref hierarchy narrows capabilities as `CoreInternal -> Core -> Bound -> Normal`. Driver probe code stores private data through `set_drvdata`, which pins a `KBox<T>`, passes the raw pointer to `dev_set_drvdata`, and records `TypeId` in `struct device_private.driver_type`.

On unbind, generic driver code obtains and drops the stored data. Normal references can be refcounted into `ARef<Device>` through `get_device`/`AlwaysRefCounted`.

## Dependencies
- C driver-core bindings: `get_device`, `put_device`, `dev_set_drvdata`, `dev_get_drvdata`, `dev_name`, `__dev_fwnode`, and `_dev_printk`.
- `ARef`, `ForeignOwnable`, `KBox`, `Opaque`, `TypeId`, and `CStr`.
- Submodule `device::property` for firmware node access.

## Integration points
- Bus abstractions implement the context macros and `AsBusDevice`.
- `driver.rs` uses `Device<CoreInternal>` to drop driver private data after unbind.
- `devres.rs`, `dma.rs`, and DRM registration require `Device<Bound>` or generic device references.
- Logging macros `dev_err!`, `dev_info!`, and related macros wrap the per-device print methods.

## Risks
- `from_raw` and `as_bound` are unsafe because callers must prove pointer validity and binding lifetime.
- The typed driver-data scheme depends on `driver_type` storage being large enough and consistently updated with `TypeId`.
- `drvdata_obtain` must match the original stored type and must only run once.
- Context markers are compile-time evidence only; bus implementations must supply correct lifetimes.

## Test/build signals
- Cross-bus build coverage validates macro-generated deref and `ARef` conversions.
- Driver bind/unbind tests should confirm private data is stored, borrowed, type-checked, and dropped once.
- Builds with and without `CONFIG_PRINTK` validate logging paths.
