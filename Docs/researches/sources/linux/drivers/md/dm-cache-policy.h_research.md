# Research: sources/linux/drivers/md/dm-cache-policy.h

## Purpose
`dm-cache-policy.h` defines the public policy interface used by dm-cache. It describes the operations a cache replacement policy must implement and the registration structure used to make policy types available by name.

## Important APIs and Data Structures
`enum policy_operation` defines `POLICY_PROMOTE`, `POLICY_DEMOTE`, and `POLICY_WRITEBACK`. `struct policy_work` carries an operation plus origin and cache block identifiers. `struct dm_cache_policy` is the policy vtable: lifecycle, lookup, optional lookup-with-work, background work, completion, dirty state, mapping load/invalidate, hints, residency, ticks, config get/set, migration gating, and private registry storage. `struct dm_cache_policy_type` describes a registered policy name, version, alias target, hint size, owner module, and create callback. The header also declares register/unregister functions.

## Control Flow
The dm-cache target creates a policy by type name, calls `lookup` on I/O, asks for background work, reports background completion with the same work pointer, mirrors dirty state changes, loads mappings from metadata at startup, periodically calls `tick`, and eventually destroys the policy. Policy modules register one or more `dm_cache_policy_type` objects during module init and unregister them at exit.

## Dependencies
The header includes `dm-cache-block-types.h` for typed block identifiers and `<linux/device-mapper.h>` for Device Mapper and kernel types. It assumes module owners and kernel list support for policy registration.

## Integration Points
This is the common contract among the dm-cache target, `dm-cache-policy.c` registry, SMQ implementation, background tracker, and metadata hint persistence. `struct policy_work` is the object passed across policy, tracker, and target migration code.

## Risks
Several hooks are optional only by convention in `dm-cache-policy-internal.h`; required hooks must be initialized by every policy. `complete_background_work` requires the exact work pointer originally issued, not a copy. Hint size is currently constrained by the registry and metadata support to zero or four bytes. `lookup` must not block, so policies must avoid sleeping allocations or I/O in that path.

## Test and Build Signals
Build signals include all policy implementations filling required vtable members and registering names no longer than `CACHE_POLICY_NAME_SIZE`. Runtime tests should verify policy selection, lookup behavior, background work lifecycle, dirty tracking, metadata mapping load, hint persistence, config status, migration enable/disable, and module unload after policy destroy.
