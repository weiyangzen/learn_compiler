# Research: sources/linux/drivers/net/fjes/fjes.h

## Purpose

This header defines the main software adapter state and shared driver constants for the FUJITSU Extended Socket network driver. It also declares cross-file functions for ethtool and debugfs integration.

## Important APIs/Data Structures

- `struct fjes_adapter` is the driver-private object stored behind the netdev. It holds the `net_device`, `platform_device`, NAPI instance, statistics, retry/timing state, workqueues, work items, IRQ flags, debugfs dentry, and embedded `struct fjes_hw`.
- Constants such as `FJES_ACPI_SYMBOL`, `FJES_MAX_QUEUES`, `FJES_TX_RETRY_INTERVAL`, `FJES_TX_RETRY_TIMEOUT`, `FJES_OPEN_ZONE_UPDATE_WAIT`, and `FJES_IRQ_WATCH_DELAY` define policy used in `fjes_main.c`.
- External globals `fjes_driver_name`, `fjes_driver_version`, and `fjes_support_mtu` are shared with support files.
- `fjes_set_ethtool_ops` and `fjes_dbg_*` declarations connect support objects to the main driver.

## Control Flow

- This header has no executable flow, but it shapes initialization: `fjes_probe` allocates `struct fjes_adapter`, initializes the work items and workqueues declared here, then passes the embedded `fjes_hw` to hardware setup.
- When `CONFIG_DEBUG_FS` is disabled, inline no-op debugfs helpers keep call sites in `fjes_main.c` unconditional.

## Dependencies

- Linux ACPI definitions and the local hardware contract from `fjes_hw.h`.
- Netdevice, workqueue, NAPI, delayed work, rtnl stats, and debugfs types indirectly through included headers.
- Compile-time `CONFIG_DEBUG_FS` selection for debugfs helper declarations versus stubs.

## Integration Points

- `fjes_main.c` owns allocation, lifecycle, IRQ/workqueue scheduling, NAPI, and netdev operations around `struct fjes_adapter`.
- `fjes_ethtool.c` reads adapter statistics and hardware state through this structure.
- `fjes_debugfs.c` exposes per-adapter status through the debugfs dentry stored here.
- `fjes_hw.c` uses `hw->back` to recover the owning adapter for control work.

## Risks

- `struct fjes_adapter` mixes IRQ, NAPI, workqueue, and hardware state; lifecycle ordering must ensure queued work cannot outlive destroyed queues or the netdev.
- Boolean flags such as `force_reset`, `open_guard`, `irq_registered`, and `interrupt_watch_enable` coordinate recovery paths and are easy to desynchronize.
- Debugfs fields only exist under `CONFIG_DEBUG_FS`, so support files must respect the same guard.
- Constants in this header drive timeout/retry behavior; changing them affects TX stalls, IRQ polling fallback, and open-time zone synchronization.

## Test/Build Signals

- Build signal: all C files including `fjes.h` must agree on the layout of `struct fjes_adapter` and linked helper declarations.
- Runtime signal: probe should initialize all work items, workqueues, NAPI, and hardware state before registration; remove should cancel/destroy them cleanly.
- Debugfs signal: with `CONFIG_DEBUG_FS`, per-adapter directories should be created and removed without dangling dentries.
- Failure signal: workqueue use-after-free, IRQ state leaks, or missing ethtool/debugfs symbols usually trace back to lifecycle contracts represented here.
