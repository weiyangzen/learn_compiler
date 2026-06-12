# Research: sources/linux/security/integrity/integrity_audit.c
## Purpose
This file implements shared audit logging helpers for integrity subsystem events.

## Important APIs/Data Structures
- `integrity_audit_msg()` is a convenience wrapper that logs without an explicit errno.
- `integrity_audit_message()` writes the full audit record, including pid, uid, auid, session, task context, operation, cause, command, optional filename, optional device/inode, result, and errno.
- The `integrity_audit=` boot parameter controls informational audit messages.

## Control Flow
Boot setup parses `integrity_audit=` into `integrity_audit_info`. Callers pass an `audit_info` classification; informational messages are skipped unless enabled. Otherwise an audit buffer is allocated, populated, and ended.

## Dependencies
The file depends on Linux audit APIs, task credentials, inode/superblock data, and `integrity.h` declarations.

## Integration Points
IMA queue, policy, key queue, and other integrity code paths call these helpers to report policy, measurement, PCR, and data collection outcomes.

## Risks
Audit suppression is intentional for info messages but can hide useful diagnostics unless the boot parameter is enabled. `fname` and superblock IDs are logged as untrusted strings where appropriate, which must be preserved for audit safety.

## Test/Build Signals
Expected signals include audit records for failures regardless of `integrity_audit=`, informational records only when enabled, and correct inclusion of file and inode metadata when supplied.
