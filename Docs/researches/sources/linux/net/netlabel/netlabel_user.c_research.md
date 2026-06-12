# Research: sources/linux/net/netlabel/netlabel_user.c

## Purpose
`netlabel_user.c` centralizes NetLabel generic netlink family registration and common audit-record setup for user-facing NetLabel operations.

## Important APIs/Data Structures
- `netlbl_netlink_init()` registers the management, CIPSOv4, CALIPSO, and unlabeled generic netlink families in order.
- `netlbl_audit_start_common()` starts an audit buffer and writes common NetLabel fields: login uid, session id, and subject context.

## Control Flow
Initialization calls each component's `*_genl_init()` and stops on the first failure. Audit setup returns `NULL` if auditing is disabled or no audit buffer can be allocated; otherwise callers append operation-specific fields and end the audit record.

## Dependencies
The file depends on generic netlink, audit, current task audit identity, LSM subject context support, and the four NetLabel component headers: management, unlabeled, CIPSOv4, and CALIPSO.

## Integration Points
`netlabel_kapi.c` calls `netlbl_netlink_init()` during subsystem initialization. Management, domain hash, unlabeled, CIPSOv4, and CALIPSO code use `netlbl_audit_start_common()` directly or through exported wrappers to produce consistent audit messages.

## Risks
Registration order matters because a later failure leaves earlier generic netlink families already registered; the surrounding boot path panics on initialization failure. Audit callers must handle `NULL` audit buffers without failing the primary operation.

## Test/Build Signals
Signals include successful family registration during NetLabel initialization and consistent audit records for add/remove/config operations when auditing is enabled, with no crash when auditing is disabled.
