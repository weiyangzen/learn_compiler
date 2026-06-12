# Research: sources/linux/include/linux/lsm_audit.h

## Purpose
Declares common LSM audit data structures and helper functions for producing audit records shared by SELinux, Smack, AppArmor, and other LSM paths.

## Important APIs/Data Structures
`struct lsm_network_audit`, `struct lsm_ioctlop_audit`, `struct lsm_ibpkey_audit`, and `struct lsm_ibendport_audit` model audit payload fragments. `struct common_audit_data` selects a data type with `LSM_AUDIT_DATA_*` constants and stores path, network, capability, IPC, task, key, file, Infiniband, lockdown, notification, anonymous inode, or netlink message data. It also holds per-LSM audit-data pointers conditionally.

## Control Flow
When `CONFIG_AUDIT` is enabled, helpers convert IPv4/IPv6 skbs to audit data, emit common LSM audit records, and log typed LSM data. Without audit, `common_lsm_audit` and `audit_log_lsm_data` are no-op stubs.

## Dependencies
Includes audit, networking, path, key, skb, Infiniband, spinlock, and kernel utility headers. IPv6 conversion is conditional on IPv6 support.

## Integration Points
Used by LSM enforcement paths to construct consistent audit records, especially network, file, key, and Infiniband decisions.

## Risks
`common_audit_data.type` must match the active union member. Per-LSM audit pointers are configuration-dependent. Missing audit configuration turns helpers into no-ops, so callers must not rely on side effects beyond logging.

## Test/Build Signals
Build with and without `CONFIG_AUDIT`, IPv6, keys, and individual LSMs. Runtime signals include correctly formatted audit messages for path, network, ioctl, key, and lockdown events.
