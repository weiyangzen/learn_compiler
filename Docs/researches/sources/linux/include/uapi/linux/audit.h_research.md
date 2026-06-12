# Research: sources/linux/include/uapi/linux/audit.h

## Purpose
`audit.h` defines the Linux audit netlink ABI: request and record message types, filter constants, rule fields/operators, status and feature records, architecture identifiers, permissions, netlink groups, and rule payload structures.

## Important APIs/Data Structures
Message constants cover control requests such as `AUDIT_GET`, `AUDIT_SET`, rule list/add/delete, TTY status, feature get/set, userspace messages, daemon records, syscall/path/CWD/proctitle records, SELinux/AppArmor/integrity/anomaly records, and kernel async records. Filter/action constants describe user, task, exit, exclude, filesystem, and io_uring filters. Rule fields include uid/gid variants, architecture, syscall args, path/watch/dir/exe, object labels, file type, and comparisons. `struct audit_status`, `struct audit_features`, `struct audit_tty_status`, and `struct audit_rule_data` are the main payloads.

## Control Flow
Audit userspace communicates over netlink: query/set audit status, install or remove filtering rules, subscribe to multicast groups, and receive generated audit records. Rule evaluation uses filter lists, action values, syscall masks, field arrays, values, and operators from this header.

## Dependencies
The header includes Linux UAPI types and architecture ELF machine constants from included kernel headers in its source context. Architecture constants combine `EM_*` machine values with audit bit flags for 64-bit and little-endian conventions.

## Integration Points
It integrates the kernel audit subsystem with `auditd`, auditctl-like tools, security modules, io_uring audit hooks, filesystem watches, and userspace record parsers.

## Risks
Audit message numbers and rule layouts are ABI-stable. Rule field/operator mistakes can silently over-audit or under-audit security-relevant events. Architecture constants must match syscall ABI, especially compat and endian variants. Message text length and key length bounds must be respected.

## Test/Build Signals
Signals include audit userspace builds, netlink status/rule round-trip tests, feature bitmap tests, parser tests for record families, syscall rule matching on native and compat architectures, and regression tests for max fields/key/message sizes.
