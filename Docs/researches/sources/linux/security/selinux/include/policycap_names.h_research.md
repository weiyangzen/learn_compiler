# Research: sources/linux/security/selinux/include/policycap_names.h

## Purpose
`policycap_names.h` defines the string names for SELinux policy capabilities. These names are used for policy parsing/reporting and for state measurement consumers that need stable human-readable capability names.

## Important APIs/Data Structures
The main data structure is `const char *const selinux_policycap_names[__POLICYDB_CAP_MAX]`, ordered to match the enum in `policycap.h`. Names include `"network_peer_controls"`, `"open_perms"`, `"extended_socket_class"`, `"always_check_network"`, `"cgroup_seclabel"`, `"nnp_nosuid_transition"`, `"genfs_seclabel_symlinks"`, `"ioctl_skip_cloexec"`, `"userspace_initial_context"`, `"netlink_xperm"`, `"netif_wildcard"`, `"genfs_seclabel_wildcard"`, `"functionfs_seclabel"`, `"memfd_class"`, and `"bpf_token_perms"`.

## Control Flow
There is no active control flow. Callers index the array by policy capability enum value and iterate up to `__POLICYDB_CAP_MAX`.

## Dependencies
The header includes `policycap.h` for the enum and array bound. It intentionally defines, rather than merely declares, the array.

## Integration Points
`ima.c` uses this array to build measured SELinux state. Policy and selinuxfs code outside this subset can use the names to expose or parse capability state. `policycap.h` declares the same symbol for external users.

## Risks
Because the header defines a global object, it must only be included where a definition is intended or build/link errors can occur. Name order must exactly match `policycap.h`; a mismatch reports or measures the wrong capability. Adding a capability without a name breaks array completeness.

## Test/Build Signals
Signals include clean linking without duplicate definitions, IMA state strings containing all policy capabilities in enum order, and policy capability display/parsing tests using the expected names.
