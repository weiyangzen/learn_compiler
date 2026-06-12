# Research: sources/linux/drivers/hwspinlock/stm32_hwspinlock.c

## Purpose

This file implements the STM32 hardware semaphore/spinlock provider. It exposes 32 hardware locks through the generic hwspinlock framework and manages the HSEM clock with runtime PM.

## Important APIs/data structures

`struct stm32_hwspinlock` stores the HSEM clock and embedded `hwspinlock_device` bank. Provider ops are `stm32_hwspinlock_trylock()`, `stm32_hwspinlock_unlock()`, and `stm32_hwspinlock_relax()`. The hardware protocol uses `STM32_MUTEX_LOCK_BIT` and `STM32_MUTEX_COREID`.

## Control flow

Probe maps the MMIO resource, allocates a bank with 32 locks, gets and enables the `hsem` clock, initializes runtime PM state, registers a managed cleanup action, assigns each lock's register address, and registers the bank at base ID 0. The driver is registered at postcore init for early reservation support.

Trylock writes lock bit plus core ID, reads the register back, and succeeds if the value matches. Unlock writes only the core ID to release. Runtime suspend disables the clock; runtime resume enables it.

## Dependencies

The driver depends on platform/OF probing, MMIO, clock APIs, runtime PM, delays, and the hwspinlock core. It matches `st,stm32-hwspinlock`.

## Integration points

Consumers use the generic hwspinlock API. The core's request/free runtime PM calls interact with this driver's runtime suspend/resume callbacks to power the HSEM block while locks are requested.

## Risks

Cleanup order is important: the managed action disables runtime PM and the clock. `pm_runtime_get_sync()` return handling in cleanup is not checked because cleanup is best-effort, but clock state must still be consistent. Fixed base ID zero assumes one provider bank. Trylock correctness depends on the hard-coded core ID bit matching this processor's hardware identity.

## Test/build signals

Build requires the STM32 provider option. Runtime validation should cover clock enable/disable, runtime PM transitions caused by request/free, correct register write/read lock acquisition, release writes, 32 lock registration, and early postcore driver registration.
