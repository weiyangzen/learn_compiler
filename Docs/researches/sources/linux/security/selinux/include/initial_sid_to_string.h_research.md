# Research: sources/linux/security/selinux/include/initial_sid_to_string.h

## Purpose
`initial_sid_to_string.h` maps SELinux initial SID numeric indexes to policy-visible string names. It is used where initial SIDs must be displayed, parsed, or matched by generated/policy code.

## Important APIs/Data Structures
The only data structure is `static const char *const initial_sid_to_string[]`. Entries include names such as `"kernel"`, `"security"`, `"unlabeled"`, `"file"`, `"init"`, `"any_socket"`, `"port"`, `"netif"`, `"netmsg"`, `"node"`, and `"devnull"`, with `NULL` placeholders for unused historical indexes.

## Control Flow
There is no active control flow. Users index into the array by initial SID constant value; element zero is intentionally unused and many legacy entries are null placeholders.

## Dependencies
The header includes `<linux/stddef.h>` under `__KERNEL__` and `<stddef.h>` otherwise so `NULL` is defined for both kernel and host-tool builds.

## Integration Points
The mapping must align with initial SID constants from generated SELinux headers such as `flask.h`. It can be included by kernel code and host-side policy tooling because it avoids kernel-only dependencies except the guarded `stddef` include.

## Risks
Index ordering is ABI-sensitive. Removing `NULL` placeholders or reordering strings would make initial SID names resolve to the wrong constants. New initial SIDs require coordinated updates to generated constants and this mapping.

## Test/Build Signals
Signals include successful kernel and host-tool builds, correct display of initial SID names, policy load compatibility, and no array-index mismatches in generated SELinux code.
