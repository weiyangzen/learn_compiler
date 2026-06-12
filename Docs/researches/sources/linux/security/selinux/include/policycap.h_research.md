# Research: sources/linux/security/selinux/include/policycap.h

## Purpose
`policycap.h` defines the numeric indexes for SELinux policy capabilities. Policy capabilities opt policy into kernel behavior changes or feature-specific semantics.

## Important APIs/Data Structures
The key data structure is an anonymous enum containing capability indexes such as `POLICYDB_CAP_NETPEER`, `POLICYDB_CAP_OPENPERM`, `POLICYDB_CAP_EXTSOCKCLASS`, `POLICYDB_CAP_ALWAYSNETWORK`, `POLICYDB_CAP_CGROUPSECLABEL`, `POLICYDB_CAP_NNP_NOSUID_TRANSITION`, `POLICYDB_CAP_GENFS_SECLABEL_SYMLINKS`, `POLICYDB_CAP_IOCTL_SKIP_CLOEXEC`, `POLICYDB_CAP_USERSPACE_INITIAL_CONTEXT`, `POLICYDB_CAP_NETLINK_XPERM`, `POLICYDB_CAP_NETIF_WILDCARD`, `POLICYDB_CAP_GENFS_SECLABEL_WILDCARD`, `POLICYDB_CAP_FUNCTIONFS_SECLABEL`, `POLICYDB_CAP_MEMFD_CLASS`, and `POLICYDB_CAP_BPF_TOKEN_PERMS`. `POLICYDB_CAP_MAX` is defined from `__POLICYDB_CAP_MAX`, and `selinux_policycap_names[]` is declared.

## Control Flow
There is no executable flow. The enum index is used to index `selinux_state.policycap[]` and `selinux_policycap_names[]`, while generated or inline helpers test whether a capability is active.

## Dependencies
The header is self-contained except for the external array definition in `policycap_names.h`.

## Integration Points
`hooks.c` branches on policy capabilities for network always-check behavior, cgroup/functionfs/genfs labeling, memfd class semantics, BPF token permissions, and related policy features. `ima.c` iterates `__POLICYDB_CAP_MAX` and uses the names array to measure every capability state.

## Risks
Enum order is policy ABI-sensitive and must match policy parsing and names. Adding a capability requires updating `policycap_names.h`, state arrays, documentation/tests, and any helper functions. Off-by-one use of `POLICYDB_CAP_MAX` versus `__POLICYDB_CAP_MAX` can skip or overrun entries.

## Test/Build Signals
Signals include successful policy load with each capability, IMA state measurement including every name, compile-time array-size consistency, and behavior tests for capability-gated SELinux semantics.
