# Research: sources/linux/security/selinux/include/conditional.h

## Purpose
`conditional.h` exposes SELinux conditional boolean APIs used by selinuxfs and policy management paths. It lets callers enumerate booleans, set boolean values, and query a boolean value by index.

## Important APIs/Data Structures
The declared APIs are `security_get_bools(struct selinux_policy *policy, u32 *len, char ***names, int **values)`, `security_set_bools(u32 len, const int *values)`, and `security_get_bool_value(u32 index)`. The main external data structure is `struct selinux_policy` from `security.h`.

## Control Flow
Enumeration takes a policy pointer and returns a count plus allocated arrays of names and values. Setting booleans submits a full value array to the security server. Single-value queries return the value at a boolean index.

## Dependencies
The header depends on local `security.h` for policy types and related security-server state.

## Integration Points
selinuxfs boolean files and policy-management code call these APIs to expose and update conditional policy booleans. AVC and policy reload flows depend on boolean updates causing appropriate decision invalidation in implementation code outside this subset.

## Risks
The caller must respect ownership of returned names/value arrays as defined by the implementation. Index-based access risks stale indexes after policy reload. `security_set_bools()` must be synchronized with policy state and AVC invalidation to avoid decisions based on old boolean values.

## Test/Build Signals
Signals include selinuxfs boolean enumeration and writes, policy reload with changed boolean sets, invalid index handling, and AVC reset/decision changes after boolean updates.
