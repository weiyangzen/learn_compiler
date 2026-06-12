# Research: sources/linux/drivers/extcon/extcon.c

## Purpose
This file implements the Linux external connector framework core. It registers the `extcon` class, owns `struct extcon_dev` lifecycle, tracks connector attach state and per-connector properties, exposes sysfs state/name/cable groups, sends raw notifier and uevent notifications, and provides lookup helpers for named and device-tree referenced extcon devices.

## Important APIs/Data Structures
The main global data are `extcon_info[]`, mapping public connector IDs to connector type masks and display names; `extcon_class`; `extcon_dev_ids`; `extcon_dev_list`; and `extcon_dev_list_lock`. `struct extcon_cable` stores per-cable sysfs attributes, type-specific property arrays, and property capability bitmaps. Exported APIs include `extcon_sync()`, `extcon_get_state()`, `extcon_set_state()`, `extcon_set_state_sync()`, property get/set/capability helpers, notifier registration helpers, `extcon_get_extcon_dev()`, `extcon_dev_allocate/free/register/unregister()`, OF lookup helpers, and `extcon_get_edev_name()`.

## Control Flow
Registration starts with `create_extcon_class()`, validates the `supported_cable` sentinel list, allocates an ID, allocates cable and mutually-exclusive sysfs groups, initializes notifier heads and locks, registers the device, then inserts it into `extcon_dev_list`. State updates find the cable index, take `edev->lock`, reject unchanged or mutually-exclusive-invalid combinations, optionally clear properties when detaching, and update the bitmask. Sync emits per-cable and all-cable raw notifier callbacks, builds `NAME=` and `STATE=` uevent environment strings from the same sysfs show helpers, and sends `KOBJ_CHANGE`. Unregistration removes the device from the global list, unregisters the device, frees ID/sysfs/notifier allocations, and drops the device reference.

## Dependencies
The file depends on Linux device/class/sysfs APIs, IDA allocation, raw notifier chains, spinlocks, mutexes, OF phandle parsing under `CONFIG_OF`, and the public extcon provider constants. It uses `GFP_ATOMIC` in `extcon_sync()` because state changes can originate from interrupt context.

## Integration Points
Provider drivers register an `extcon_dev` and call state/property APIs when hardware detects connector changes. Consumer drivers locate devices by name or phandle and register notifier blocks. Sysfs users observe `/sys/class/extcon/extconN/state`, `name`, per-cable `cable.N/name`, `cable.N/state`, and `mutually_exclusive` marker groups. Device-tree integration is via the `extcon` phandle property.

## Risks
`state` is a 32-bit bitmask, so supported cables above 32 are rejected. Raw notifier callbacks run synchronously and can affect latency. `extcon_set_state()` performs `(state & BIT(index))` where `state` is boolean, so the expression only sets bit 0 for true; intended behavior likely needs `state ? BIT(index) : 0`. The source also contains duplicated comment markers in places, which are harmless, but this subset should be compiled to catch any drift. Uevent environment buffers are fixed at 120 bytes and may truncate long multi-cable `STATE=` content.

## Test/Build Signals
Build signals are successful compilation of `drivers/extcon/extcon.o` and providers using exported symbols. Runtime signals include sysfs state reflecting cable changes, notifier callbacks firing once per sync, uevents containing `NAME` and `STATE`, and mutually-exclusive masks returning `-EPERM` for invalid combinations. Device-tree lookup paths should return `-EPROBE_DEFER`, `-ENODEV`, or a valid extcon device according to provider registration timing.
