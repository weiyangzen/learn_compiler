# Research: sources/linux/security/landlock/audit.h

## Purpose
Declares the compact audit interface used by Landlock enforcement code while allowing audit-related calls to compile away when `CONFIG_AUDIT` is disabled.

## Important APIs and Data Structures
- `enum landlock_request_type` identifies ptrace, filesystem topology, filesystem access, network access, abstract Unix socket scope, and signal scope denials.
- `struct landlock_request` bundles `common_audit_data`, layer index, access mask, per-layer masks, optional-access universe, and compact deny masks.
- `landlock_log_denial()` and `landlock_log_drop_domain()` are real functions with audit enabled and stubs otherwise.

## Control Flow
Enforcement code constructs a `struct landlock_request` near the denial site and calls `landlock_log_denial()`. Non-audit builds inline the call to nothing, enabling dead-code elimination of request construction in guarded paths.

## Dependencies
Depends on Linux audit/LSM audit headers plus Landlock access and credential declarations.

## Integration Points
Used throughout `fs.c`, `net.c`, and `domain.h` hierarchy cleanup. It is the stable boundary between enforcement decisions and audit emission.

## Risks
The request structure has conditional semantics rather than separate constructors, so callers can create invalid combinations if they bypass the documented field requirements. Include ordering must avoid circular dependency issues with `cred.h`.

## Test/Build Signals
Audit-on builds should link against `audit.c`; audit-off builds should use stubs and omit `audit.o`. KUnit tests in `audit.c` validate key helper behavior when audit is enabled.
