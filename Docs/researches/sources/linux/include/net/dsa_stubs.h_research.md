# Research: sources/linux/include/net/dsa_stubs.h

## Purpose
`dsa_stubs.h` provides a small callable stub interface for code that may need DSA functionality without directly depending on DSA core availability.

## Important APIs/data structures
When `CONFIG_NET_DSA` is enabled, it declares `struct dsa_stubs`, the global `dsa_stubs` pointer, and `dsa_conduit_hwtstamp_validate`. The stub currently exposes conduit hardware timestamp validation.

## Control flow
`dsa_conduit_hwtstamp_validate` returns success immediately for non-DSA devices. For DSA conduit devices, it asserts `rtnl_lock`, relies on DSA core still being registered while `netdev_uses_dsa()` is true, and calls `dsa_stubs->conduit_hwtstamp_validate`. With DSA disabled, the helper always returns success.

## Dependencies
It depends on netdevice, timestamping types, mutex/RTNL locking assumptions, and `net/dsa.h`.

## Integration points
This header lets non-DSA networking code validate hardware timestamp settings on conduit devices while keeping DSA internals behind a stub table.

## Risks
Correctness relies on RTNL serialization and the global stub pointer being valid whenever `netdev_uses_dsa()` is true. Disabled-config stubs skip validation entirely.

## Test/build signals
Build signals include enabled and disabled `CONFIG_NET_DSA`. Runtime validation should test timestamp configuration on DSA conduit devices under RTNL and on non-DSA devices.
