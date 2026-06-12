# Research: sources/linux/include/uapi/linux/dqblk_xfs.h

## Purpose
This header defines XFS quota-manager `quotactl(2)` commands and userspace data structures for reading and updating user, group, and project quotas.

## Important APIs/data structures
XFS-specific commands are encoded with `XQM_CMD()`, with `XQM_COMMAND()` detecting the `X` command namespace. Command constants include quota on/off, get quota, set limits, get status, remove quota storage, sync, get versioned status, and get next quota at or above an ID.

`fs_disk_quota_t` stores per-ID quota limits, usage, timers, warning counts, realtime block quotas, quota type flags, and a field mask for updates. `fs_qfilestat_t` and `fs_quota_stat_t` report legacy quota-file and quota subsystem status. `struct fs_quota_statv` is the versioned status structure, adding project quota information and explicit padding for extension.

## Control flow
Userspace issues `quotactl(2)` with an XFS command and a quota type such as `XQM_USRQUOTA`, `XQM_GRPQUOTA`, or `XQM_PRJQUOTA`. For `Q_XSETQLIM`, the caller fills `d_fieldmask` with `FS_DQ_*` bits to select which limits, timers, warnings, or accounting counts should change. For `Q_XGETQSTATV`, userspace supplies the desired `qs_version`; if the kernel rejects it, callers can retry with a lower supported version.

## Dependencies
The header includes `linux/types.h`. It depends on `quotactl(2)` command encoding and XFS-specific quota subsystem behavior outside this file.

## Integration points
It integrates with XFS administration tools, quota reporting utilities, project quota management, and filesystem maintenance commands. The structures use 512-byte basic block units for block counts and limits.

## Risks
The structures are ABI-stable and 64-bit aligned, so padding and signed timer fields must be preserved. Quota expiration can use 40-bit signed timestamps through high-byte timer fields and `FS_DQ_BIGTIME`; callers that only read 32-bit timer fields can mis-handle large dates. `FS_DQ_ACCT_MASK` fields are only settable for filesystems with non-transactional quotas requiring userspace quotacheck.

## Test/build signals
Compile tests should verify type sizes and offsets on 32-bit and 64-bit builds. Runtime tests should exercise read-only `Q_XGETQUOTA`, field-masked `Q_XSETQLIM`, `Q_XGETNEXTQUOTA` iteration, and `Q_XGETQSTATV` version fallback.
