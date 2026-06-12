# Research: sources/linux/drivers/resctrl/mpam_resctrl.c

## Purpose

This file connects the ARM64 MPAM driver to the generic resctrl filesystem. It selects MPAM classes that can represent resctrl L2, L3, MBA, and monitoring resources; initializes resctrl resource/domain metadata; translates resctrl CLOSID/RMID operations to MPAM PARTID/PMG operations; handles CDP emulation; and onlines/offlines resctrl domains with CPU hotplug.

## Important APIs/Data Structures

- `mpam_resctrl_controls[RDT_NUM_RESOURCES]` stores MPAM-backed resctrl control resources.
- `mpam_resctrl_counters[]` stores selected MPAM classes for supported monitoring events.
- `domain_list_lock` serializes modifications to resctrl domain lists.
- `cdp_enabled` tracks global CDP emulation using separate instruction/data PARTIDs.
- `cacheinfo_ready` gates setup until cacheinfo device init has completed.
- Resctrl arch callbacks implemented here include allocation capability queries, CDP enable, CLOSID/RMID encoding, task/CPU MPAM context updates, monitor context allocation/free, RMID reads, config get/update, domain updates, and control reset.

## Control Flow

`mpam_resctrl_setup()` waits for cacheinfo, initializes resource domain lists, selects usable cache controls through `mpam_resctrl_pick_caches()`, selects an MBA class through topology and traffic checks, initializes selected control resources, selects counters through `mpam_resctrl_pick_counters()`, initializes monitor exposure, validates that allocation or monitoring exists, and calls `resctrl_init()`.

Class selection is conservative. Cache controls require L2 or L3 cache classes with usable CPOR and full CPU coverage. MBA requires usable MBW_MAX, full CPU coverage, topology matching L3, and traffic that matches L3 egress. CSU monitoring is exposed as L3 occupancy when a cache class has usable CSU counters.

CPU online calls `mpam_resctrl_online_cpu()`, which creates or updates per-resource domains for the CPU and then notifies generic resctrl. Domain allocation maps MPAM components to `rdt_ctrl_domain` and/or `rdt_l3_mon_domain`, including separate monitor backing components per event. CPU offline removes CPU masks, calls resctrl offline hooks, and frees domains when both control and monitor sides are empty.

Config updates from resctrl are handled by `resctrl_arch_update_one()` and `resctrl_arch_update_domains()`. Bitmap resources map to MPAM CPBM; MBA percentages convert to MPAM `MBW_MAX` fixed-point values. Monitor reads currently accept L3 occupancy only and call `mpam_msmon_read()` with a CSU monitor configuration.

## Dependencies

The file depends on generic resctrl internals, MPAM device APIs from `mpam_internal.h`, ARM64 MPAM task/CPU helpers, cacheinfo, CPU hotplug locking, RCU/SRCU list traversal, wait queues, and CLOSID/RMID conventions selected by Kconfig.

## Integration Points

- Called by `mpam_devices.c` during MPAM enable and disable.
- Implements architecture hooks consumed by generic resctrl code.
- Uses MPAM task helpers to program MPAM0_EL1 data/instruction PARTID and PMG for tasks and CPU defaults.
- Uses `mpam_apply_config()` to push resctrl allocations to MPAM hardware.
- Uses `mpam_msmon_read()` and monitor IDA helpers for occupancy reads.

## Risks

- CDP is marked expert and can cause out-of-range PARTID behavior if resctrl is mounted repeatedly; non-expert builds reject enabling it.
- Resctrl assumes L3-shaped monitoring, so non-L3 MPAM classes are exposed only when topology and traffic checks pass.
- `resctrl_arch_rmid_read()` currently rejects events other than L3 occupancy, despite setup structures for MBM events.
- Setup waits indefinitely for `cacheinfo_ready`; this is expected after `device_initcall_sync()` but is still a sequencing dependency.
- Domain allocation and teardown mix RCU, SRCU, CPU locks, and resctrl callbacks; lock ordering is critical.

## Test/Build Signals

Build requires `CONFIG_ARM64_MPAM_RESCTRL_FS`, generic resctrl filesystem support, cacheinfo, and ARM64 MPAM helpers. Runtime signals include successful `resctrl_init()`, visible L2/L3/MB resources when classes meet criteria, correct CPU domain online/offline behavior, successful CLOSID/RMID task switches, and monitor context allocation for occupancy. The file conditionally includes `test_mpam_resctrl.c` under `CONFIG_MPAM_KUNIT_TEST`, but that file is outside this work item.
