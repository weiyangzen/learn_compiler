# Research: sources/linux/include/linux/cgroup_dmem.h

## Purpose
Declares the device-memory cgroup charging API and disabled-config stubs for accounting external/device memory regions against cgroup limits.

## Important APIs/Data Structures
- Forward declarations: `dmem_cgroup_region` and `dmem_cgroup_pool_state`.
- Enabled APIs register/unregister a region, try to charge usage, uncharge usage, test eviction value, and put pool-state references.
- Disabled stubs return `NULL`, `-EOPNOTSUPP`, `false`, or no-op values.

## Control Flow
A device-memory provider registers a named region, attempts to charge allocations with `dmem_cgroup_try_charge()`, stores the returned pool state if successful, uncharges on free, and drops pool state references when done.

## Dependencies
Includes kernel types and lockless list support. The declarations are controlled by cgroup/device-memory configuration.

## Integration Points
Device or memory providers can use this API to make non-standard memory consumption visible to cgroup policy without depending on full controller internals.

## Risks
Callers must handle `-EOPNOTSUPP` and `NULL` stubs in disabled builds. Charge/uncharge size mismatches can leak quota or underflow accounting. Pool-state lifetime must follow put/uncharge rules.

## Test/Build Signals
Build signals include missing config-protected declarations. Runtime tests should cover registration failure, charge denial, uncharge, eviction-value decisions, pool ref release, and disabled-config behavior.
