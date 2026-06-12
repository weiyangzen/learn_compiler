# Research: sources/linux/rust/kernel/driver.rs

## Purpose
`driver.rs` provides bus-independent Rust driver registration infrastructure: layout contracts for C driver structs, generic registration/unregistration, module macro support, and adapter helpers for ACPI/OF ID matching.

## Important APIs/data structures
- Unsafe trait `DriverLayout` describes a bus-specific C driver type, its private data type, and the offset of embedded `struct device_driver`.
- Unsafe trait `RegistrationOps` supplies bus-specific register/unregister callbacks.
- `Registration<T>` owns a pinned bus driver registration and unregisters in pinned drop.
- Macro `module_driver!` creates a one-driver kernel module around `Registration`.
- Trait `Adapter` provides common ACPI and OF ID-table lookup helpers.

## Control flow
`Registration::new` zero/default-initializes the bus-specific driver structure, attaches a generic `post_unbind_rust` callback to the embedded `device_driver`, then calls the bus-specific `register`. Drop calls the matching unregister function.

After a device is removed and devres callbacks have run, `post_unbind_callback` casts the C `struct device` to `Device<CoreInternal>` and obtains/drops the typed driver private data. Adapter ID helpers call ACPI/OF match functions and use raw ID indices to return static driver info.

## Dependencies
- `device.rs` for driver-private data storage and post-unbind cleanup.
- `device_id.rs` through ACPI/OF table index lookup.
- `ThisModule`, `Opaque`, `PinInit`, and module metadata.
- C driver-core callback field `p_cb.post_unbind_rust`.

## Integration points
- Bus abstractions implement `RegistrationOps` for PCI, platform, auxiliary, or other driver structs.
- Bus-specific module macros wrap `module_driver!`.
- Driver traits described in the module docs use `Device<Core>` and `Device<CoreInternal>` from `device.rs`.

## Risks
- `DEVICE_DRIVER_OFFSET` must exactly match the embedded `device_driver` location.
- `RegistrationOps::unregister` is only valid after successful registration; `Registration` encodes this by existing only after init success.
- `post_unbind_callback` assumes `DriverData` matches the value stored during probe.
- Adapter ID lookup is config-gated; callers must handle `None` when ACPI/OF support is absent or no match exists.

## Test/build signals
- Build tests for each bus abstraction validate layout offsets and macro expansion.
- Bind/unbind runtime tests should confirm post-unbind driver data drop after devres callbacks.
- ACPI/OF matching tests should verify returned `IdInfo` corresponds to the matched table entry.
