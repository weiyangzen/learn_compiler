# Research: sources/linux/drivers/hwspinlock/sprd_hwspinlock.c

## Purpose

This file implements the Spreadtrum hardware spinlock provider. It registers a 32-lock hardware bank with the generic hwspinlock framework and configures the block to record master/user IDs for diagnostics.

## Important APIs/data structures

`struct sprd_hwspinlock_dev` stores the MMIO base, enable clock, and embedded `hwspinlock_device` bank. Provider ops are `sprd_hwspinlock_trylock()`, `sprd_hwspinlock_unlock()`, and `sprd_hwspinlock_relax()`. Register helpers define record control, per-lock master ID, and per-lock token addresses.

## Control flow

Probe requires an OF node, allocates the provider object with space for 32 locks, maps MMIO, gets and enables the `enable` clock, registers a managed cleanup action, enables user-ID recording, assigns each lock's token-register address to `lock[i].priv`, stores drvdata, and registers the bank at base ID 0.

Trylock reads the token register and succeeds when it returns zero. On failure it reads the master/user ID for that lock and logs the owner. Unlock writes the documented not-taken token value. Relax delays briefly with `ndelay(10)`.

## Dependencies

The driver depends on OF platform probing, MMIO mapping, clock APIs, delays, and the hwspinlock core.

## Integration points

It matches `sprd,hwspinlock-r3p0`. Consumers see a generic bank of 32 locks after provider registration. Diagnostics integrate with the hardware master/user ID recording feature.

## Risks

Probe fails without a device-tree node. The failure path depends on managed cleanup to disable the clock. Logging a warning on every failed trylock could be noisy under expected contention. As with other providers, base ID is fixed at zero and assumes a single bank.

## Test/build signals

Build requires `CONFIG_HWSPINLOCK_SPRD`. Runtime tests should verify clock enable/disable, user-ID recording setup, all 32 token addresses, trylock success/failure behavior, owner warning content, unlock token writes, and managed cleanup on probe errors.
