# Research: sources/linux/kernel/cgroup/misc.c

## Purpose
This file implements the miscellaneous cgroup controller, a generic hierarchical limiter for small enumerated resources such as SEV, SEV-ES, or TDX identifiers. It tracks capacity, max limits, current usage, peak usage, and max-hit events.

## Important APIs and Data Structures
The controller uses `struct misc_cg` and per-resource `struct misc_res` fields defined in the misc cgroup headers. File-local state includes `misc_res_name[]`, `root_cg`, and `misc_res_capacity[]`. Exported APIs are `misc_cg_set_capacity()`, `misc_cg_try_charge()`, and `misc_cg_uncharge()`. Cgroup callbacks are `misc_cg_alloc()` and `misc_cg_free()`, registered in `misc_cgrp_subsys`.

## Control Flow
Providers call `misc_cg_set_capacity()` to publish host capacity for a resource type. Consumers call `misc_cg_try_charge()`, which walks from the target cgroup to the root, atomically adds usage, checks both the cgroup max and global capacity, updates watermarks, and rolls back all partial charges on failure. `misc_cg_uncharge()` walks the same hierarchy and subtracts usage.

Userspace writes `misc.max` as `resource value` or `resource max`; the parser validates the resource name and stores the new limit if capacity exists. Reads of `misc.current`, `misc.peak`, `misc.capacity`, `misc.events`, and `misc.events.local` iterate valid resource types and print capacity, usage, watermarks, or event counts.

## Dependencies
The file depends on cgroup core, atomic64 counters, resource type definitions from `linux/misc_cgroup.h`, optional KVM SEV and Intel TDX configuration symbols, cgroup file notifications, kernfs cftypes, and seq_file output.

## Integration Points
Architecture or virtualization code uses the exported capacity and charge APIs around allocation of miscellaneous resources. The cgroup controller exposes the same cftypes on legacy and default hierarchies, with `capacity` only on the root and `max`, `events`, and `events.local` hidden on the root.

## Risks
The resource-name array must stay synchronized with `enum misc_res_type` and configuration-dependent resource counts. Capacity zero disables charging, so provider initialization order matters. Hierarchical rollback after a failed charge must exactly undo partial usage. Event accounting is best-effort and per-resource; callers must use the same cgroup and amount for uncharge as for charge.

## Test and Build Signals
Build coverage should include configurations with and without SEV and TDX resource types. Runtime tests should set capacity, write limits, charge nested cgroups, trigger capacity and max failures, verify rollback and event notifications, read current and peak counters, and ensure zero-capacity resources reject charges and are hidden from output unless usage/events exist.
