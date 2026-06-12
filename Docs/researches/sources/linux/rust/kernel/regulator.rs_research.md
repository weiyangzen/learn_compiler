# Research: sources/linux/rust/kernel/regulator.rs

## Purpose

This file wraps the Linux regulator consumer API for Rust drivers. It models regulator handles with type-state so callers can distinguish a handle that owns an enable reference from one that only owns the base `regulator_get` reference.

## Important APIs and Data Structures

`Regulator<State>` is parameterized by sealed `RegulatorState` implementations `Enabled` and `Disabled`. `Enabled` disables on drop; `Disabled` only puts the regulator. `Error<State>` returns both the kernel error and the still-owned regulator when a state transition fails. `Voltage` is a transparent microvolt wrapper. Convenience functions `devm_enable` and `devm_enable_optional` expose devres-managed enable paths.

## Control Flow

`Regulator::<Disabled>::get` calls `regulator_get`. `Regulator::<Enabled>::get` gets a disabled handle and then calls `try_into_enabled`. State transitions use `ManuallyDrop` to transfer the raw regulator pointer into the target state only after `regulator_enable` or `regulator_disable` succeeds; on failure, the original typed regulator is returned in `Error`. `Drop` conditionally calls `regulator_disable` based on `State::DISABLE_ON_DROP`, then always calls `regulator_put`.

## Dependencies

The module depends on `bindings` for regulator C functions, `Device` and `Bound` for device-scoped devres calls, `CStr` for supply names, and `error::{from_err_ptr, to_result, Result}` for translating C return values.

## Integration Points

Drivers can store `Regulator<Enabled>` in device private data when they need lifecycle-controlled power. Simpler probe/remove use cases can call `devm_enable` or `devm_enable_optional` and delegate cleanup to devres. Voltage programming integrates through `set_voltage` and `get_voltage` on either state.

## Risks

The raw `inner` pointer may be opaque and possibly null if allowed by the C API, so it must only be used through regulator functions. Failed enable/disable transitions must not leak the `regulator_get` reference or double-disable. `is_enabled` is only available for states implementing `IsEnabled`, currently `Disabled`, which encodes a conservative check surface.

## Test and Build Signals

The main validation signal is compile-time type-state enforcement plus doctest examples for enabling, disabling, voltage access, and devres-managed enable. Runtime behavior depends on regulator framework availability and generated bindings for `include/linux/regulator/consumer.h`.
