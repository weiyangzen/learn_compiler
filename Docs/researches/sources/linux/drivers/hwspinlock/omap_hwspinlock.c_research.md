# Research: sources/linux/drivers/hwspinlock/omap_hwspinlock.c

## Purpose

This file implements the OMAP/TI hardware spinlock provider for the generic hwspinlock framework. It supports OMAP4-style and related TI/K3 hardware blocks whose lock registers are memory-mapped.

## Important APIs/data structures

The provider exposes `omap_hwspinlock_ops` with `trylock`, `unlock`, and `relax`. It uses `SYSSTATUS_OFFSET` to derive the number of locks and `LOCK_BASE_OFFSET` as the base of per-lock registers. Each `struct hwspinlock.lock[i].priv` is set to the mapped register address for that lock.

## Control flow

Probe maps the MMIO resource, enables runtime PM long enough to read `SYSSTATUS`, extracts the number-of-locks encoding, powers the block down through runtime PM, validates the encoding, allocates a `hwspinlock_device`, initializes each lock's private MMIO pointer, and registers the bank with base ID 0.

`omap_hwspinlock_trylock()` acquires a hardware lock by reading the lock register; the hardware returns zero when the lock was not taken and is acquired by the read. `omap_hwspinlock_unlock()` writes zero to release. `omap_hwspinlock_relax()` inserts a short interconnect-friendly delay while spinning.

## Dependencies

The driver depends on platform devices, OF matching, MMIO helpers, runtime PM, delays, and the hwspinlock core. It is registered at `postcore_initcall()` so board code can reserve locks early.

## Integration points

It matches device-tree compatibles `ti,omap4-hwspinlock`, `ti,am64-hwspinlock`, and `ti,am654-hwspinlock`. Consumers use the generic hwspinlock APIs after this provider registers its bank.

## Risks

Only one hwspinlock block is supported because base ID is fixed at zero. The number-of-locks decode requires exactly one low nibble bit set and a value no larger than 8; unexpected hardware encodings fail probe. Runtime PM is relied on by the core after registration, so provider device PM behavior must remain correct.

## Test/build signals

Build requires the OMAP/TI Kconfig option and hwspinlock core. Runtime checks should verify MMIO mapping, PM resume/read/put sequence, correct lock count calculation, successful registration, trylock/read acquisition semantics, unlock writes, and early availability from postcore init.
