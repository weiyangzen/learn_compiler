# Research: sources/linux/security/apparmor/include/audit.h

## Purpose
This header defines AppArmor audit modes, audit operation strings, and the central audit-data structure shared by mediation code. It lets file, capability, IPC, networking, mount, profile-management, and io_uring checks report denials and noteworthy allowed accesses consistently.

## Important APIs/data structures
`enum audit_mode` controls profile-level logging policy, ranging from normal auditing to quiet or audit-all behavior. `enum audit_type` classifies AppArmor-specific audit records such as denied, allowed, status, error, kill, and audit. `struct apparmor_audit_data` extends `common_audit_data` with AppArmor fields: operation, class, subject credential/label, path/name, requested and denied masks, tags, peer labels, resource limits, network tuple data, mount data, profile-interface data, and io_uring target data. `DEFINE_AUDIT_DATA()` initializes the structure for a hook.

## Control flow
Callers initialize an audit record with `DEFINE_AUDIT_DATA()`, populate class-specific fields, then call `aa_audit()` or `aa_audit_msg()` directly or indirectly through permission helpers. `aa_audit_error()` sets an error, emits an error audit record, and returns the error. `complain_error()` converts common access-denied errors to success for complain-mode behavior.

## Dependencies
The header depends on Linux audit and LSM audit infrastructure plus AppArmor `file.h` and `label.h`. It references `aa_profile`, `aa_label`, `audit_buffer`, `audit_krule`, and `lsm_prop`.

## Integration points
`ipc.c` uses `DEFINE_AUDIT_DATA()` and custom callbacks for signal audits. `lsm.c` uses operation constants such as `OP_OPEN`, `OP_MOUNT`, `OP_SIGNAL`, and `OP_URING_OVERRIDE`. `lib.c` permission checking fills `request`, `denied`, `error`, and `subj_label` before invoking `aa_audit_msg()`.

## Risks
The union in `apparmor_audit_data` relies on callers filling only the branch matching the callback. Mis-set `class`, `op`, or `common.type` can produce misleading audit records. Quiet and complain behavior means audit decisions must be applied after permissions are fully computed.

## Test/build signals
Build signals include `CONFIG_AUDIT` hook registration for audit-rule helpers. Runtime signals are correctly formatted audit records for denials, complain-mode allowed records, profile load/remove status messages, and callback-specific fields for signal, network, mount, rlimit, and io_uring events.
