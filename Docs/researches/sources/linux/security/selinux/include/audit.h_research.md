# Research: sources/linux/security/selinux/include/audit.h

## Purpose
`audit.h` declares the SELinux implementation of Audit LSM rule handling. It lets the audit subsystem create, match, free, identify, and refresh SELinux-aware audit rules.

## Important APIs/Data Structures
The declared APIs are `selinux_audit_rule_avc_callback()`, `selinux_audit_rule_init()`, `selinux_audit_rule_free()`, `selinux_audit_rule_match()`, and `selinux_audit_rule_known()`. The interface passes audit fields/operators, rule strings, opaque rule pointers, `struct lsm_prop`, and `struct audit_krule`.

## Control Flow
Audit rule setup calls `selinux_audit_rule_init()` to parse and allocate an opaque SELinux rule. Matching later calls `selinux_audit_rule_match()` against an LSM property containing a context identifier. AVC reset events call `selinux_audit_rule_avc_callback()` so cached audit rule state can track policy changes. Rule teardown calls `selinux_audit_rule_free()`, while audit hook registration uses `selinux_audit_rule_known()` to detect SELinux fields.

## Dependencies
The header depends on `<linux/audit.h>` and `<linux/types.h>`. It is consumed by `hooks.c`, which registers audit hooks under `CONFIG_AUDIT`, and by SELinux audit-rule implementation code outside this listed subset.

## Integration Points
`hooks.c` registers these functions with LSM audit hooks and registers the AVC callback during SELinux initialization. The audit subsystem treats rule storage opaquely, so this header is the narrow contract between audit and SELinux policy/context matching.

## Risks
Policy reload can invalidate rule internals, making the AVC callback required for correctness. Opaque rule allocation/freeing creates ownership risk if callers mix subsystems or skip `selinux_audit_rule_free()`. Matching must handle unknown fields/operators without incorrectly accepting audit records.

## Test/Build Signals
Build signal is `CONFIG_AUDIT` coverage with SELinux enabled. Runtime signals include audit rules using SELinux subject/object fields, AVC reset after policy reload, and clean allocation/free paths under audit rule churn.
