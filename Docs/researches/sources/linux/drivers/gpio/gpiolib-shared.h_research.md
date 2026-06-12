# Research: sources/linux/drivers/gpio/gpiolib-shared.h

## Purpose
This header defines the shared GPIO public/internal interface and the runtime shared descriptor lock helpers. It supplies stubs when `CONFIG_GPIO_SHARED` is disabled while still exposing `struct gpio_shared_desc` and its managed getter declaration.

## Important APIs/Data Structures
The key data structure is `struct gpio_shared_desc`, containing the underlying `struct gpio_desc`, a `can_sleep` flag, cached configuration state, use/high counters, and either a mutex or spinlock. APIs include `gpiochip_setup_shared()`, `gpio_device_teardown_shared()`, `gpio_shared_add_proxy_lookup()`, and `devm_gpiod_shared_get()`.

The header also defines `DEFINE_LOCK_GUARD_1(gpio_shared_desc_lock, ...)`, which selects the mutex or spinlock path based on `can_sleep`, and `gpio_shared_lockdep_assert()` for verifying the correct lock is held.

## Control Flow
Provider registration calls setup/teardown helpers if shared GPIO support is enabled; otherwise the stubs return success or no-op. Consumers of a shared proxy call `devm_gpiod_shared_get()` and then use the lock guard when updating shared descriptor state.

## Dependencies
The header depends on cleanup lock-guard support, lockdep, mutexes, spinlocks, and GPIO forward declarations. It is tied to the implementation in `gpiolib-shared.c`.

## Integration Points
It is the compile-time connection between GPIO provider setup, proxy lookup creation, and shared GPIO consumer drivers. The lock guard is intended to make shared descriptor access consistent across sleeping and non-sleeping GPIO controllers.

## Risks
The stubs make shared-GPIO support disappear silently when disabled; callers that require sharing semantics must be gated by configuration or handle degraded behavior. Misusing the lock guard or updating counters without holding the selected lock can break shared-state accounting.

## Test/Build Signals
Builds should cover `CONFIG_GPIO_SHARED=y` and disabled. Runtime tests should verify that shared consumers obtain the same `gpio_shared_desc`, lockdep assertions pass, and stub builds do not leave unresolved symbols.
