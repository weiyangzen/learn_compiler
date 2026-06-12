# Research: sources/linux/drivers/base/power/power.h

## Purpose
This header is the internal glue layer for driver-core power management. It provides common initialization helpers, config-sensitive declarations, wake-IRQ definitions, and cross-file prototypes used by the PM implementation files under `drivers/base/power/`.

## Important APIs/Data Structures
- Initialization helpers:
  `device_pm_init_common()`, `pm_runtime_early_init()`, `device_pm_init()`.
- Wake IRQ support:
  `struct wake_irq` and related external helpers for arm/disarm and attach/detach.
- Cross-file PM declarations for:
  runtime PM internals, sysfs helpers, wakeup sysfs helpers, PM QoS sysfs helpers, DPM list access, and device-PM list operations.
- Inline helpers:
  `to_device(struct list_head *entry)`, `device_pm_initialized(struct device *dev)`.
- Config-gated stubs for non-PM or non-PM-sleep builds.

## Control Flow
- `device_pm_init_common()` lazily initializes the device power spinlock and PM QoS pointer once per device.
- `pm_runtime_early_init()` either seeds runtime PM disable depth for PM-enabled builds or falls back to common initialization only.
- `device_pm_init()` composes common init, sleep-state init, and runtime-PM init into the standard per-device setup sequence.
- The rest of the file is declaration plumbing:
  in disabled configurations it replaces real functions with no-op or minimal stubs so callers can remain unconditional.

## Dependencies
- `<linux/pm_qos.h>` and `struct device`.
- Many declarations correspond to implementations in sibling PM source files such as `main.c`, `sysfs.c`, `wakeup_stats.c`, and runtime PM internals.
- Heavy use of `CONFIG_PM` and `CONFIG_PM_SLEEP` to shape the available interface.

## Integration Points
- Included by PM implementation files such as `common.c`, `clock_ops.c`, and `qos.c`.
- Provides the shared internal contract for device initialization and for system-sleep list management.
- Allows the broader driver core to call PM setup helpers without carrying local config branches.

## Risks
- The header’s stubs encode semantic fallbacks, not just empty declarations; if callers assume real PM behavior in no-PM builds, the mismatch will be silent.
- `device_pm_initialized()` means “in DPM list” with `CONFIG_PM_SLEEP` but degrades to `device_is_registered()` otherwise, so users must understand the config-specific definition.
- Because this is an internal coordination header, mismatched declarations here can break several PM translation units at once.

## Test/Build Signals
- The main signals are compile-time:
  the header should support clean builds with `CONFIG_PM` and/or `CONFIG_PM_SLEEP` toggled on and off.
- Useful validation targets are per-device initialization paths and any code that calls PM helpers unconditionally across configuration variants.
