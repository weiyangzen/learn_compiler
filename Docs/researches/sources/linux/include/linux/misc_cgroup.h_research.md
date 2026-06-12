# Research: sources/linux/include/linux/misc_cgroup.h

## Purpose
This header defines the miscellaneous cgroup controller interface used to account and limit small host resources that do not justify dedicated controllers, such as AMD SEV ASIDs and Intel TDX HKIDs when enabled.

## Important APIs/Data Structures
`enum misc_res_type` conditionally lists supported resource types and always ends with `MISC_CG_RES_TYPES`. With `CONFIG_CGROUP_MISC`, `struct misc_res` tracks max, watermark, usage, and events counters, and `struct misc_cg` embeds cgroup subsystem state, event files, and per-resource accounting. Public APIs include `misc_cg_set_capacity()`, `misc_cg_try_charge()`, `misc_cg_uncharge()`, `get_current_misc_cg()`, and `put_misc_cg()`.

## Control Flow
Resource providers set global capacity, charge a target cgroup before consuming a resource, and uncharge when releasing it. Current-task users obtain a referenced misc cgroup and later put it. Disabled builds return success/no-op or `NULL`.

## Dependencies
The enum depends on KVM SEV and TDX config symbols. Full structures and helpers depend on `CONFIG_CGROUP_MISC` and include `linux/cgroup.h`; otherwise only stubs are provided.

## Integration Points
It connects cgroup resource accounting with virtualization resource managers and exposes `misc.events` and `misc.events.local` style accounting through cgroup files.

## Risks
Conditional enum members mean resource IDs vary with config. Callers must not assume a real cgroup object when the controller is disabled. Charges and uncharges must be balanced to avoid leaking quota.

## Test/Build Signals
Builds should cover configs with no misc resources, SEV, TDX, and disabled `CONFIG_CGROUP_MISC`. Runtime signals include capacity setting, charge rejection at limits, events/watermark updates, and balanced uncharge behavior.
