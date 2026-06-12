# Research: sources/linux/drivers/net/ethernet/amazon/ena/ena_debugfs.h

## Purpose

This header declares ENA debugfs lifecycle hooks and provides no-op inline replacements when debugfs is disabled.

## Important APIs/Data Structures

- `ena_debugfs_init(struct net_device *dev)` creates ENA debugfs entries when `CONFIG_DEBUG_FS` is enabled.
- `ena_debugfs_terminate(struct net_device *dev)` removes ENA debugfs entries when `CONFIG_DEBUG_FS` is enabled.
- When `CONFIG_DEBUG_FS` is not enabled, both functions are static inline no-ops.

## Control Flow

The header selects between real external declarations and no-op definitions at compile time based on `CONFIG_DEBUG_FS`.

## Dependencies

It includes Linux debugfs and netdevice headers plus `ena_netdev.h` for `struct ena_adapter` details used by the implementation. `ena_netdev.h` is outside this work item's source list, so this report treats it as an external dependency visible from the include.

## Integration Points

The ENA netdev lifecycle can call these hooks unconditionally because the header hides the debugfs configuration difference. `ena_debugfs.c` provides the real implementations under the same `CONFIG_DEBUG_FS` guard.

## Risks

Consumers must include this header rather than declaring the functions manually, otherwise builds without debugfs could fail. The dependency on `ena_netdev.h` means type changes in adapter state can affect the debugfs implementation and any callers.

## Test/Build Signals

Build should be tested with `CONFIG_DEBUG_FS=y` and unset. With debugfs enabled, the real object should link. Without it, callers should compile against the inline stubs and no debugfs symbols should be required.
