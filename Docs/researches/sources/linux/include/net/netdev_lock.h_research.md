# Research: sources/linux/include/net/netdev_lock.h

## Purpose
This header defines netdevice instance locking helpers and lockdep integration for netdev operations serialization.

## Important APIs and Data Structures
It provides inline helpers for `netdev_trylock()`, `netdev_assert_locked()`, nested lock assertions, `netdev_need_ops_lock()`, ops/full lock transitions, compatibility lock/unlock wrappers, lock ordering comparison, lockdep class setup, RCU dereference under device lock, and the `netdev_debug_event()` notifier hook.

## Control Flow
Callers acquire the appropriate netdev instance lock before operations that need serialized access to device state or ops. Compatibility helpers use the device's needs-lock predicate. Lockdep classes and assertions document expected ownership and catch ordering mistakes during testing.

## Dependencies
It depends on `struct net_device` lock fields, lockdep maps, netdevice configuration, and notifier events.

## Integration Points
It integrates core netdev lifecycle, drivers, rtnl/netlink operations, and debug notifier paths that validate netdev locking.

## Risks
Incorrect lock transitions can deadlock or leave ops unprotected. `netdev_lock_dereference()` must be used only when the relevant lock or RCU read-side protection is held.

## Test and Build Signals
Build signals include lockdep and non-lockdep builds. Runtime signals include absence of lockdep warnings during device operations and correct behavior for devices that do or do not require ops locking.
