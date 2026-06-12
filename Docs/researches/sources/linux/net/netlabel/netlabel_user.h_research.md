# Research: sources/linux/net/netlabel/netlabel_user.h

## Purpose
`netlabel_user.h` declares shared NetLabel netlink and audit helper functions used by the NetLabel control-plane files.

## Important APIs/Data Structures
- `netlbl_netlink_auditinfo()` fills `struct netlbl_audit` with current subject LSM properties, audit login uid, and session id.
- `netlbl_netlink_init()` initializes all NetLabel netlink families.
- `netlbl_audit_start_common()` starts common NetLabel audit records.

## Control Flow
Command handlers call `netlbl_netlink_auditinfo()` before mutating configuration. They then pass the filled audit structure to domain hash, DOI, or unlabeled helpers, which use `netlbl_audit_start_common()` for logging.

## Dependencies
The header includes kernel audit, capability, netlink, generic netlink, sk_buff, and NetLabel types. The inline helper depends on security and audit current-task APIs.

## Integration Points
This header is included by every NetLabel generic netlink component and by domain-hash audit code. It is the small shared bridge between user-triggered operations and audit metadata.

## Risks
Audit identity is captured from the current task at handler time; asynchronous follow-up code should use the captured structure rather than re-reading current state. Callers must tolerate audit allocation failure from `netlbl_audit_start_common()`.

## Test/Build Signals
Compilation verifies access to the current security/audit helpers. Runtime audit tests should show common `netlabel` fields on management, DOI, and unlabeled configuration records.
