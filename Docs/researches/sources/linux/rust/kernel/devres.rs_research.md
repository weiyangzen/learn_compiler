# Research: sources/linux/rust/kernel/devres.rs

## Purpose
`devres.rs` wraps Linux device-resource management for Rust. It lets Rust resources be revoked or dropped when a bound device unbinds, while also supporting explicit Rust-owner drop.

## Important APIs/data structures
- `Devres<T>` owns an `ARef<Device>` and an `Arc<Inner<T>>`.
- `Inner<T>` embeds a `devres_node` and a `Revocable<T>`.
- `Devres::new` registers a devres node that revokes access on device unbind.
- `access`, `try_access`, `try_access_with`, and `try_access_with_guard` expose revocable data access.
- `devres::register` stores arbitrary pinned `T` in a `KBox` and drops it through a devm action.

## Control flow
`Devres::new` initializes a `devres_node` with release/free callbacks, initializes the `Revocable<T>`, adds the node to the bound device, and forgets an extra `Arc` reference for devres ownership. On unbind, the release callback revokes access; the free callback drops the devres-held `Arc`.

When a `Devres<T>` handle drops first, it revokes without waiting for an RCU grace period, removes the node if still registered, and drops the extra `Arc` reference. `register` uses `devm_add_action_or_reset` to run a `ForeignOwnable` drop callback at unbind or registration failure.

## Dependencies
- Device context `Device<Bound>` proves the device is currently bound.
- `Revocable`, `Arc`, `ARef`, RCU guard support, `ForeignOwnable`, and `KBox`.
- C devres bindings: `devres_node_init`, `devres_node_add`, `devres_node_remove`, `devres_set_node_dbginfo`, and `devm_add_action_or_reset`.

## Integration points
- DRM registration uses `devres::register` to unregister devices at unbind.
- Bus and subsystem code can wrap MMIO mappings, IRQ registrations, class devices, and other device-bound resources.
- `Device<Bound>` access can bypass revocation checks only when the same device is supplied.

## Risks
- Correctness depends on devres release completing before device unbind finishes.
- `access` compares raw device pointers; it is sound only because a matching `Device<Bound>` proves non-revocation for that scope.
- The extra `Arc` for devres ownership must be balanced in both callback and early-drop paths.
- The inline-never base helpers avoid symbol-export issues; changing them may instantiate unavailable C calls in driver modules.

## Test/build signals
- Build checks should cover generic `Devres<T>` monomorphizations from modules.
- Runtime tests should cover unbind-first and handle-drop-first ordering, failed registration, and revocation denial after unbind.
- RCU-access tests should exercise `try_access_with_guard`.
