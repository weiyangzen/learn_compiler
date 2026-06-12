# Research: sources/linux/security/device_cgroup.c

## Purpose
`device_cgroup.c` implements the legacy device controller for cgroups. It tracks allow/deny device exceptions, exposes the `devices.list`, `devices.allow`, and `devices.deny` files, propagates hierarchy changes, and checks device access permissions for mknod/open-style operations.

## Important APIs/Data Structures
- `struct dev_cgroup` stores default behavior, exception lists, behavior version, online state, and cgroup CSS state.
- Exception helpers include `dev_exceptions_copy()`, `dev_exception_add()`, `dev_exception_rm()`, `dev_exception_clean()`, and matching functions.
- Hierarchy helpers include `parent_has_perm()`, `parent_allows_removal()`, `may_allow_all()`, `revalidate_active_exceptions()`, and `propagate_exception()`.
- `devcgroup_update_access()` parses writes and updates controller state.
- `devcgroup_access_write()` is the kernfs write handler.
- `devcgroup_check_permission()` is the exported permission check API.

## Control Flow
Online and free callbacks initialize and release per-cgroup device state. Reads of `devices.list` print either the default allow-all line or each exception with type, major/minor, access bits, and behavior version.

Writes parse commands of the form allow/deny plus device type, major/minor, and access mask. The update path validates parent permissions, handles allow-all or deny-all requests, adds or removes exceptions, and propagates restrictive changes down the subtree so children cannot exceed parent policy. Permission checks first consult attached BPF cgroup device programs, then fall back to legacy exception matching.

## Dependencies
- Kernel cgroup core, kernfs, seq_file, RCU, mutexes, lists, slab allocation, user copy helpers, and cgroup BPF device hooks.
- Device cgroup public definitions and access/type bitmasks.
- Exported symbol users call `devcgroup_check_permission()`.

## Integration Points
- Cgroup v1 device controller files are backed by this implementation.
- Device access sites call `devcgroup_check_permission()` to enforce cgroup policy.
- BPF cgroup device programs can override or participate before legacy checks.
- Parent-child cgroup constraints integrate with cgroup hierarchy lifecycle.

## Risks
- Hierarchical propagation must prevent children from retaining permissions removed from parents.
- Exception matching has exact and partial paths; wildcard major/minor behavior is easy to mis-handle.
- Writes must validate syntax, access masks, parent permissions, and online state under the correct locks.
- BPF and legacy paths must agree on allow/deny semantics.
- Versioned behavior in output can affect userspace parsers.

## Test/Build Signals
- Build coverage requires the device cgroup controller and optional cgroup BPF device support.
- Runtime signals include contents of `devices.list` and errors from `devices.allow` or `devices.deny` writes.
- Tests should cover allow-all, deny-all, wildcard devices, parent restriction propagation, child exception revalidation, BPF denial, and exported permission checks for read/write/mknod access.
