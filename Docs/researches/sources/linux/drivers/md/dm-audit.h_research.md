# Research: sources/linux/drivers/md/dm-audit.h

## Purpose
`dm-audit.h` declares the device-mapper audit logging API and provides no-op stubs when audit support is disabled. It lets DM target code call audit helpers without scattering `CONFIG_DM_AUDIT` conditionals.

## Important APIs/data structures
When `CONFIG_DM_AUDIT` is enabled, the header declares `dm_audit_log_bio()` and `dm_audit_log_ti()`, plus inline wrappers `dm_audit_log_ctr()`, `dm_audit_log_dtr()`, and `dm_audit_log_target()`. When disabled, the same public helpers compile to empty inline functions. The APIs accept `struct bio`, `sector_t`, `struct dm_target`, audit type constants, operation strings, module/message prefixes, and integer result values.

## Control flow
Enabled builds route constructor and destructor logging to `dm_audit_log_ti(AUDIT_DM_CTRL, ...)`, target event logging to `dm_audit_log_ti(AUDIT_DM_EVENT, ...)`, and bio logging to `dm_audit_log_bio()`. Disabled builds return immediately from inline stubs.

## Dependencies
The header includes `<linux/device-mapper.h>` and `<linux/audit.h>`. It depends on device-mapper target definitions and audit event constants in enabled builds.

## Integration points
DM target modules include this header to log target lifecycle and events. The C implementation in `dm-audit.c` provides the enabled symbols. The header isolates the rest of the DM tree from direct audit implementation details.

## Risks
Because disabled builds compile to no-ops, callers must not rely on side effects from audit helper arguments beyond normal expression evaluation. Operation strings and result semantics are caller-defined, so inconsistent use can produce misleading audit records. Direct use of `dm_audit_log_ti()` is discouraged by the comment; wrappers should be preferred for clearer audit type selection.

## Test/build signals
Build testing should cover both `CONFIG_DM_AUDIT=y` and disabled configurations. Enabled builds should link against `dm-audit.c`; disabled builds should compile callers without undefined symbols. Runtime validation is audit-log content for constructor, destructor, target events, and bio events.
