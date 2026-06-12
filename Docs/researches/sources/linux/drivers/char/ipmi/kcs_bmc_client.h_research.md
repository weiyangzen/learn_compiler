# Research: sources/linux/drivers/char/ipmi/kcs_bmc_client.h

## Purpose
Defines the consumer-side contract for the KCS BMC subsystem: how higher-level drivers register themselves, bind to KCS devices, and receive IRQ-driven events.

## Important APIs/data structures
- `struct kcs_bmc_driver_ops`: `add_device()` and `remove_device()` hooks for subsystem-wide consumer drivers.
- `struct kcs_bmc_driver`: registry node holding the consumer ops.
- `struct kcs_bmc_client_ops`: currently just the interrupt/event callback.
- `struct kcs_bmc_client`: per-device active-client handle linking ops to `struct kcs_bmc_device`.
- Helper declarations: driver register/unregister, device enable/disable, event-mask update, and register/status accessors.

## Control flow
- A consumer registers a `struct kcs_bmc_driver`; the broker calls `add_device()` for every existing and future KCS device.
- The consumer opens exclusive access to a channel via `kcs_bmc_enable_device()`, receives callbacks through `event()`, then releases it with `kcs_bmc_disable_device()`.

## Dependencies
- IRQ return types plus the base KCS BMC definitions from `kcs_bmc.h`.

## Integration points
- Shared by user-facing bridges such as the miscdevice IPMI adapter and the serio adapter.
- Complements `kcs_bmc_device.h`, which defines the provider-side hardware contract.

## Risks
- The API surface is intentionally small, so consumers must implement their own higher-level protocol state and locking.
- Exclusive-client semantics are implied by the enable/disable helpers, not by the type system.

## Test/build signals
- Build signal is the subsystem split between driver registration and per-device client activation.
- Runtime signal is whatever the consumer exposes after receiving `add_device()` and `event()` callbacks.
