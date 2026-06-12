# Research: sources/linux/drivers/hwspinlock/sun6i_hwspinlock.c

## Purpose

This file implements the Allwinner SUN6I-compatible hardware spinlock provider. It dynamically determines the number of supported locks from the hardware status register and registers them with the generic hwspinlock framework.

## Important APIs/data structures

`struct sun6i_hwspinlock_data` stores the registered bank pointer, reset control, AHB clock, optional debugfs root, and lock count. Provider ops are `sun6i_hwspinlock_trylock()` and `sun6i_hwspinlock_unlock()`. Optional debugfs exposes the supported lock count.

## Control flow

Probe maps MMIO resource 0, obtains the AHB clock and reset control, deasserts reset, enables the clock, reads `SPINLOCK_SYSSTATUS_REG`, decodes bits 28-30 into a lock count, allocates a bank, assigns each lock's register address, initializes debugfs, registers managed cleanup, stores drvdata, and registers the bank at base ID 0.

Trylock reads the per-lock register and succeeds when it returns zero. Unlock writes zero. Cleanup removes debugfs, disables the clock, and asserts reset.

## Dependencies

The driver depends on platform/OF probing, MMIO mapping, clock APIs, reset controls, optional debugfs, and the hwspinlock core. It matches `allwinner,sun6i-a31-hwspinlock`.

## Integration points

It integrates with device tree as a SUN6I-compatible provider and with userspace debug tooling through `debugfs/sun6i_hwspinlock/supported` when debugfs is enabled. Consumers use generic hwspinlock APIs.

## Risks

The lock-count decode works around contradictory datasheet descriptions by treating values 1 through 4 as 32 through 256 locks. Unsupported encodings fail probe. Debugfs creation failure is non-fatal and normalized to NULL. Error paths must restore reset and clock state correctly. Fixed base ID zero assumes one block per SoC.

## Test/build signals

Build requires the SUN6I provider option. Runtime checks should validate reset/clock sequencing, status-register decode for expected lock counts, debugfs supported count, lock register address calculation, cleanup on probe failure, and standard trylock/unlock behavior.
