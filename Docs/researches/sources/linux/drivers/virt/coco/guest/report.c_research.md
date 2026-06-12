# Research: sources/linux/drivers/virt/coco/guest/report.c

## Purpose
Implements a shared configfs interface for Trusted Security Module attestation reports. It lets userspace create per-report configfs items, write report descriptors such as nonce/input blob and optional service fields, and read provider-generated output, certificate, or manifest blobs.

## Important APIs/Data Structures
Exports `tsm_report_register()` and `tsm_report_unregister()` for one active provider. Core structures are global `provider`, `struct tsm_report_state`, `struct tsm_report`, `struct tsm_report_desc`, and provider `struct tsm_report_ops`. Configfs attributes include `generation`, `provider`, `privlevel`, `privlevel_floor`, `service_provider`, `service_guid`, `service_manifest_version`, and binary `inblob`, `outblob`, `auxblob`, `manifestblob`.

## Control Flow
Module init registers a `tsm` configfs subsystem and a default `report` group. Creating an item allocates `tsm_report_state` and increments provider item count. Writes update descriptor fields and advance `write_generation`. Reads first try cached blobs; if stale, they take the write lock, clear old blobs, call `provider.ops->report_new()`, update `read_generation`, and return the selected blob.

## Dependencies
Depends on configfs, `linux/tsm.h`, rwsems, atomics, kvalloc cleanup, GUID parsing, and provider drivers that implement `report_new` and optional visibility callbacks.

## Integration Points
SEV, TDX, and Arm CCA provider drivers register their `tsm_report_ops` here. Userspace consumes `/sys/kernel/config/tsm/report/<item>/...` once configfs is mounted. Provider visibility callbacks tailor attributes to backend capabilities.

## Risks
Only one provider can be registered at a time, and registration is refused if configfs items already exist. Generation arithmetic prevents unlimited writes without reads but can return `-EBUSY` to abusive userspace. Blob lifetimes are provider-owned after `report_new()` and freed on regeneration or config item release. Provider unregister with live items leaves existing items unable to generate new reports.

## Test/Build Signals
Tests should cover configfs subsystem creation/removal, provider registration conflicts, item create/drop count handling, descriptor writes, stale cache regeneration, provider visibility filtering, and provider unregister while items are present.
