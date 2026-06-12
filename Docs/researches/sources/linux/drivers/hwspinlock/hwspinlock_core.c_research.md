# Research: sources/linux/drivers/hwspinlock/hwspinlock_core.c

## Purpose

This file implements the generic hardware spinlock framework. It provides exported APIs for requesting, freeing, locking, unlocking, timing out, busting, and device-tree translating hardware spinlocks supplied by platform provider drivers.

## Important APIs/data structures

The core stores registered locks in a global radix tree keyed by global lock ID. `HWSPINLOCK_UNUSED` is a radix-tree tag marking available locks. `hwspinlock_tree_lock` protects all tree modifications and request/free state changes.

Exported APIs include `__hwspin_trylock()`, `__hwspin_lock_timeout()`, `__hwspin_unlock()`, `hwspin_lock_bust()`, `of_hwspin_lock_get_id()`, `of_hwspin_lock_get_id_byname()`, `hwspin_lock_register()`, `hwspin_lock_unregister()`, `devm_hwspin_lock_register()`, `devm_hwspin_lock_unregister()`, `hwspin_lock_request_specific()`, `hwspin_lock_free()`, `devm_hwspin_lock_request_specific()`, and `devm_hwspin_lock_free()`.

The core works with `struct hwspinlock`, `struct hwspinlock_device`, and `struct hwspinlock_ops` from `hwspinlock_internal.h`.

## Control flow

Provider drivers allocate a `struct hwspinlock_device` with a flexible array of locks and register it through `hwspin_lock_register()` or the managed variant. Registration initializes each local spinlock, links it to the bank, inserts it into the radix tree at `base_id + index`, and tags it unused.

Consumers request a lock by global ID using `hwspin_lock_request_specific()`. The core verifies the radix-tree entry exists, checks that the unused tag is set, gets the provider module, runtime-resumes the provider device, clears the unused tag, and returns the lock. Freeing reverses this by runtime-putting the provider, setting the unused tag, and releasing the module reference.

Lock acquisition has two layers. The local `spinlock_t` prevents same-host concurrent acquisition and optionally disables preemption/interrupts based on mode. The provider `trylock()` then attempts the actual hardware lock. On success the core issues an explicit memory barrier. Unlock issues a barrier before the provider `unlock()` and then releases the local spinlock state. Timeout locking repeatedly calls trylock until success or deadline, optionally using provider `relax()`.

Device-tree helpers parse `hwlocks` phandles and translate a provider-relative index into a global ID by finding the registered provider bank whose device node matches the phandle.

## Dependencies

The file depends on radix-tree APIs, spinlocks, mutexes, runtime PM, module ownership, device tree parsing, jiffies, delay functions, and provider-specific `hwspinlock_ops`. It exports GPL-only symbols to consumers and providers.

## Integration points

Provider drivers integrate by filling `hwspinlock_device.lock[].priv` and registering ops. Consumer drivers integrate by resolving a global ID, requesting a lock, and using public hwspinlock APIs from `linux/hwspinlock.h`. Runtime PM integration keeps provider hardware powered while a lock is requested, not just while actively held.

## Risks

The framework is sensitive to context rules. Modes that disable preemption or interrupts must not sleep, while `HWLOCK_RAW` shifts local serialization responsibility to the caller. Timeout loops can burn CPU or interconnect bandwidth if users choose long atomic timeouts. Unregister fails if any lock is requested, so provider remove depends on consumers freeing locks. Device-tree lookup uses RCU iteration over the radix tree; provider registration must complete before consumers expect IDs, otherwise `-EPROBE_DEFER` is returned. Memory barriers are central to cross-processor correctness and should not be weakened.

## Test/build signals

Build requires `CONFIG_HWSPINLOCK`. Runtime tests should cover provider registration/unregistration, duplicate ID rejection, request/free tag transitions, runtime PM get/put behavior, lock/unlock in all modes, timeout behavior, provider relax callbacks, DT ID resolution, and unregister failure while locks are in use.
