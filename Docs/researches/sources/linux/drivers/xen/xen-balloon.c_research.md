# Research: sources/linux/drivers/xen/xen-balloon.c

## Purpose
This file provides the sysfs-facing portion of the Xen balloon driver. It registers the `xen_memory` subsystem/device, exposes balloon statistics and controls, and watches xenstore for memory target updates.

## Important APIs and Data Structures
`xen_balloon_init()` registers the balloon device and xenstore notifier. `watch_target()` reacts to `memory/target` changes. Sysfs attributes expose `target_kb`, `target`, scheduling/retry knobs, `scrub_pages`, and read-only `info/current_kb`, `info/low_kb`, and `info/high_kb`. The file uses global `balloon_stats`, `xen_scrub_pages`, and optional `xen_saved_max_mem_size`.

## Control Flow
Initialization registers a bus named `xen_memory`, creates a device with attribute groups, and registers a xenstore notifier. Once xenstore is available, the notifier installs a watch on `memory/target`. On watch events, the driver reads the new target in KiB, computes a target-difference adjustment for non-PV non-dom0 guests on first fire, and calls `balloon_set_new_target()`. Sysfs stores require `CAP_SYS_ADMIN` and update the target in pages.

## Dependencies
The file depends on Xen balloon core, xenbus watches/notifiers, memory hotplug state, capability checks, sysfs device/bus APIs, and Xen feature/page helpers.

## Integration Points
Xen toolstacks update xenstore `memory/target`, which drives `balloon_set_new_target()`. Administrators can use `/sys/devices/system/xen_memory/...` style sysfs attributes to inspect and change the target. Memory hotplug integration restores `max_mem_size` from `xen_saved_max_mem_size` when needed.

## Risks
Target conversion between KiB, bytes, and pages must be consistent. The first-watch `target_diff` adjustment is subtle and domain-type dependent. Sysfs target writes parse with `simple_strtoull()`/`memparse()` and do not validate trailing text. Watch registration failure only logs an error.

## Test and Build Signals
Build requires Xen balloon and xenbus support. Runtime signals include a registered `xen_memory` bus/device, readable balloon stats, `CAP_SYS_ADMIN`-gated target writes, successful xenstore watch registration, and balloon target changes when `memory/target` changes.
