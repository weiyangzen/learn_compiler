# Research: sources/linux/include/trace/events/avc.h

## Purpose
This header defines the `avc` trace system event for SELinux access vector cache audit decisions. It records the effective request, denial, audit mask, result, and textual security contexts.

## Important APIs/Data Structures
The sole tracepoint is `selinux_audited`. It accepts `struct selinux_audit_data *`, source context string, target context string, and target class string. Entry fields store requested, denied, audited, result, and the three strings.

## Control Flow
SELinux audit code calls the tracepoint after an access decision is audited. `TP_fast_assign` copies scalar values from `selinux_audit_data` and assigns dynamic strings for source context, target context, and class. `TP_printk` emits the masks and contexts.

## Dependencies
It includes `linux/tracepoint.h` and depends on SELinux internal audit structures being visible where the event is used.

## Integration Points
Generated `avc:selinux_audited` traces integrate with SELinux access-control debugging and audit correlation, without changing the normal audit log path.

## Risks
Security context strings can be long or sensitive, so enabling the event may expose policy-relevant information to trace consumers. Callers must provide valid string pointers for the trace assignment.

## Test/Build Signals
Signals include successful SELinux builds with the trace header, a generated `avc/selinux_audited` format file, and runtime output showing requested/denied/audited masks plus source and target contexts.
