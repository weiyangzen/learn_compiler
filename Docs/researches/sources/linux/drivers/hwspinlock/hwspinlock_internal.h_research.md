# Research: sources/linux/drivers/hwspinlock/hwspinlock_internal.h

## Purpose

This internal header defines the provider-facing data structures used by the hardware spinlock core and SoC-specific provider drivers.

## Important APIs/data structures

`struct hwspinlock_ops` defines provider callbacks: required `trylock()` and `unlock()`, optional `bust()`, and optional `relax()`. `struct hwspinlock` represents one hardware lock and stores its owning bank, the core-managed local `spinlock_t`, and provider-owned `priv` data. `struct hwspinlock_device` represents a bank with device pointer, ops, base global ID, number of locks, and a flexible array of locks. `hwlock_to_id()` maps a lock pointer back to its global ID.

## Control flow

Provider drivers include this header, allocate a bank large enough for all locks, initialize each `lock[i].priv`, and call the core registration API. The core fills `bank`, initializes local spinlocks, and uses `hwlock_to_id()` for tree operations, request/free state, and diagnostic paths.

## Dependencies

The header depends on core kernel `spinlock.h` and `device.h`. It also forward-declares `struct hwspinlock_device` for use in `struct hwspinlock`.

## Integration points

This header is private to `drivers/hwspinlock` provider implementations and the core. Public consumers normally use `linux/hwspinlock.h` instead.

## Risks

The flexible array requires providers to allocate with `struct_size()` or equivalent sizing. Incorrect allocation size can corrupt memory. `hwlock_to_id()` assumes the lock pointer belongs to the bank's contiguous flexible array; passing an unrelated pointer gives invalid IDs. Provider callbacks must not sleep because the core invokes them while in non-sleepable locking paths.

## Test/build signals

Build validation comes from compiling every provider that includes this header. Runtime validation comes indirectly from correct global IDs, successful registration of all locks in a bank, and provider callback behavior under core lock/unlock tests.
