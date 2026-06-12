# Research: sources/linux/drivers/md/dm-audit.c

## Purpose
`dm-audit.c` emits Linux audit records for device-mapper control and event operations. It centralizes formatting of audit messages for mapped devices, target constructor/destructor/control operations, and bio-level events.

## Important APIs/data structures
The exported APIs are `dm_audit_log_ti()` and `dm_audit_log_bio()`. The internal helper `dm_audit_log_start()` checks audit state and allocates an `audit_buffer`. Key external structures are `struct dm_target`, `struct mapped_device`, `struct bio`, `struct audit_buffer`, and the device-mapper table/disk objects used to derive major/minor numbers.

## Control flow
`dm_audit_log_start()` returns `NULL` when auditing is off or buffer allocation fails; otherwise it writes common `module=` and `op=` fields. `dm_audit_log_ti()` gets the mapped device from the target table, extracts the mapped disk's major/minor, and formats either control records (`AUDIT_DM_CTRL`) with task info and target error/success text or event records (`AUDIT_DM_EVENT`) with an unknown sector placeholder. It appends `res=` and ends the audit record. `dm_audit_log_bio()` logs a bio event against the bio's block device major/minor and supplied sector/result.

## Dependencies
The file depends on Linux audit APIs, module export APIs, device-mapper core APIs, bio/block-device helpers, `dm-audit.h`, and `dm-core.h`. It requires audit event constants such as `AUDIT_DM_CTRL` and `AUDIT_DM_EVENT`.

## Integration points
Device-mapper target modules call wrappers from `dm-audit.h`, which route here when `CONFIG_DM_AUDIT` is enabled. The code integrates with the kernel audit subsystem and with device-mapper table/mapped-device internals to identify the mapped device in audit records.

## Risks
The code assumes `ti->table` resolves to a valid mapped device and that the target remains live while logging. Audit allocation can fail or auditing can be off, in which case records are silently skipped. Control records use `!result ? ti->error : "success"`, so callers must pass result values consistently with that convention. Bio records log the underlying `bio->bi_bdev`, not necessarily a mapped-device disk, which is appropriate only for callers that pass the intended bio.

## Test/build signals
Build signals require `CONFIG_DM_AUDIT` and matching audit/device-mapper definitions. Runtime signals include audit records for target constructor/destructor/control paths and bio events, with correct `module`, `op`, `dev`, `sector`, and `res` fields. Tests should include audit disabled, audit enabled, success and failure target operations, and event logging from bios.
