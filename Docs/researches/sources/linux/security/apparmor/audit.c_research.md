# Research: sources/linux/security/apparmor/audit.c

## Purpose

`audit.c` centralizes AppArmor audit message formatting, audit-mode decisions, kill/complain behavior, and audit rule integration for matching AppArmor labels in the Linux audit subsystem.

## Important APIs and Data Structures

- `audit_mode_names[]`, `aa_audit_type[]`, and `aa_class_names[]` translate internal modes, audit event types, and AppArmor classes to strings.
- `audit_pre()` writes common AppArmor audit fields: type, operation, class, info/error, namespace/profile/label, and object name.
- `aa_audit_msg()` sends an AppArmor audit event through `common_lsm_audit()`.
- `aa_audit()` converts `AUDIT_APPARMOR_AUTO` into audit/allowed/denied/kill behavior based on profile mode and event error.
- `struct aa_audit_rule`, `aa_audit_rule_init/free/known/match()` integrate AppArmor label matching with audit rules.

## Control Flow

Callers fill `struct apparmor_audit_data` and invoke `aa_audit()` or `aa_audit_msg()`. `aa_audit()` suppresses successful events unless profile audit mode requires them, maps errors to complain or denied events, suppresses quiet modes, optionally turns denied events into kill events, attaches the subject label, and sends the formatted message. If kill mode is selected, it signals the target task or current task. Audit-rule functions parse a label expression and later test whether an event label is a subset of the rule label.

## Dependencies

The file depends on Linux audit APIs, `common_lsm_audit`, signal delivery, AppArmor labels, policy namespaces, secids, and policy mode macros such as `AUDIT_MODE()`, `COMPLAIN_MODE()`, and `KILL_MODE()`.

## Integration Points

All AppArmor mediation files use this auditing layer through type-specific callbacks. The audit rule functions plug AppArmor into kernel audit filtering for `AUDIT_SUBJ_ROLE`.

## Risks

Audit output is a userspace-visible interface, so string and field changes can affect log parsers. Incorrect auto-mode mapping could either hide denials or over-log allowed operations. Kill-mode signal delivery must target the right task. Rule parsing currently treats rules as root-namespace labels, which is an intentional limitation with namespace implications.

## Test and Build Signals

Signals include correctly formatted audit records for allow, deny, complain, quiet, and kill modes; audit filtering by AppArmor subject role; no logs for quiet successes; and correct error returns from `aa_audit()` in complain mode. Build coverage requires `AUDIT` and AppArmor enabled.
