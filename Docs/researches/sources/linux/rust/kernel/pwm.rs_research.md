# Research: sources/linux/rust/kernel/pwm.rs

## Purpose

This file provides Rust abstractions for the Linux PWM subsystem. It wraps PWM devices and chips, defines a Rust trait for PWM controller operations, creates C vtables, and ties PWM chip registration to device lifetime through devres.

## Important APIs/Data Structures

`Waveform` mirrors `struct pwm_waveform` with period, duty length, and duty offset in nanoseconds. `RoundingOutcome` describes whether a requested waveform was exact/rounded down or rounded up. `Device` wraps `pwm_device` and provides `hwpwm`, `chip`, `label`, `set_waveform`, `round_waveform`, and `get_waveform`.

`PwmOps` is the driver trait with associated `WfHw` hardware waveform representation and hooks for request, capture, waveform conversion, read, and write. `RoundedWaveform<WfHw>` carries conversion status plus hardware data. `PwmOpsVTable` wraps `struct pwm_ops`, and `create_pwm_ops` builds callback tables.

`Chip<T>` wraps `pwm_chip`, exposes chip metadata, device access, driver data, and `new`. `UnregisteredChip` enforces one registration path, and internal `Registration` removes the chip on drop. `module_pwm_platform_driver!` wraps platform-driver registration with the `PWM` namespace import.

## Control Flow

Consumer operations on `Device` call C PWM helpers and convert waveforms between Rust and C structs. Controller registration starts with `Chip::new`, which calls `pwmchip_alloc`, initializes driver private data in place, installs a release callback and ops table, wraps the chip in `ARef`, and returns `UnregisteredChip`. `register` calls `__pwmchip_add`, creates a devres registration guard, and returns a refcounted chip.

C callbacks in `Adapter<T>` cast raw chip/device pointers to Rust wrappers, optionally obtain the bound parent device, call the corresponding `PwmOps` method, serialize or deserialize `WfHw` when needed, and return errno-compatible integers.

## Dependencies

The file depends on PWM bindings, device context APIs, platform-driver support through the macro, devres, `ARef`/`AlwaysRefCounted`, `Opaque`, `container_of!`, pin-init, and error conversion helpers.

## Integration Points

PWM controller drivers implement `PwmOps`, allocate a `Chip` from a bound parent platform device, then register it during probe. Consumers use `Device` methods through PWM core callbacks. The module integrates with the C PWM core through `struct pwm_ops` and with device lifetime through embedded `struct device` refcounting plus devres.

## Risks

The file has many raw-pointer boundaries. Callback casts rely on PWM core validity guarantees. `WfHw` must fit within `PWM_WFHWSIZE`; `build_assert!` enforces this in serialization paths. `release_callback` drops driver private data and then calls the original C release; double-initialization or missed initialization would be serious. `bound_parent_device` uses `unwrap_unchecked`, relying on PWM core callback context. Registration failure after allocation must preserve correct `pwmchip_put` cleanup.

## Test/Build Signals

Compile-time signals include `build_assert!` for hardware waveform size and vtable type checking for every callback. Runtime error signals come from PWM C helper return codes, `from_err_ptr`, `devres::register`, and driver hook errno conversion. No local tests are present.
