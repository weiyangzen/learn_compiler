# Research: sources/linux/drivers/cpufreq/cpufreq_governor_attr_set.c

## Purpose
This file implements the generic sysfs attribute-set plumbing used by CPUFreq governors that expose shared tunables. It centralizes kobject show/store dispatch and shared usage-count management for governor attribute sets.

## Important APIs/Data Structures
- `struct gov_attr_set` is the shared object managed here; it contains the `kobject`, `policy_list`, `update_lock`, and `usage_count`.
- `struct governor_attr` is the per-attribute wrapper that carries governor-specific `show` and `store` callbacks.
- Exported symbols are `governor_sysfs_ops`, `gov_attr_set_init()`, `gov_attr_set_get()`, and `gov_attr_set_put()`.
- `to_gov_attr()` converts a generic sysfs `attribute` back into a governor attribute descriptor.

## Control Flow
- Sysfs reads arrive at `governor_show()`, which converts the `attribute` and `kobject` back into governor objects and delegates to the governor-specific `show` callback.
- Sysfs writes arrive at `governor_store()`, which locks `attr_set->update_lock`, rejects writes when the usage count is zero, then calls the governor-specific `store` callback.
- `gov_attr_set_init()` initializes a fresh attribute set for the first policy: create the policy list, initialize the mutex, set `usage_count = 1`, and link the policy's list node.
- `gov_attr_set_get()` increments `usage_count` and links another policy node into the shared list for system-wide tunables.
- `gov_attr_set_put()` removes one policy from the list, decrements the count, and if it reaches zero destroys the mutex and drops the kobject reference so the governor-specific release path can free the enclosing state.

## Dependencies
- Depends on `cpufreq_governor.h` for `gov_attr_set`, `governor_attr`, and `to_gov_attr_set()`.
- Uses the generic kernel kobject/sysfs API and mutex locking.

## Integration Points
- `cpufreq_governor.c` installs `governor_sysfs_ops` into each DBS governor's `kobj_type` and uses the get/put helpers to share one sysfs object across policies when drivers do not support per-policy governors.
- Governor-specific files provide the actual attribute objects and their show/store callbacks; this file only multiplexes them.
- The release side is completed by the `kobj_type.release` hook set in `cpufreq_governor.c`, which frees the enclosing `dbs_data`.

## Risks
- The `usage_count` and policy list are the reference model for shared governor tunables. Incorrect increment/decrement behavior would leak kobjects or free tunables while policies still reference them.
- `governor_store()` intentionally blocks writes after teardown with `-EBUSY`; weakening that gate can create late writes into released governor state.
- Because list membership is modified under `update_lock`, callers must not manipulate `policy_list` independently or lock ordering will become fragile.

## Test/Build Signals
- This file is a small infrastructure layer; build success is driven by DBS governors linking against its exported symbols.
- Runtime signals include correct creation/removal of governor tunable directories and consistent tunable sharing across multiple policies on systems without per-policy governors.
- Good regressions include repeated governor attach/detach cycles, shared-policy governor unloading, and concurrent sysfs writes during policy teardown.
