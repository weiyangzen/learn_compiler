# Research: sources/linux/security/integrity/ima/ima_main.c

## Purpose
This file is IMA's central LSM hook dispatcher. It maps file, exec, mmap, kernel-read/load, key, kexec, and critical-data events into policy decisions, measurement collection, appraisal, auditing, and cache maintenance.

## Important APIs/data structures
- Global `ima_appraise`, `ima_hash_algo`, `hash_setup_done`, and `ima_disabled` control appraisal and hashing setup.
- `process_measurement()` is the core file measurement/appraisal engine.
- Hook wrappers include `ima_file_check()`, `ima_bprm_check()`, `ima_creds_check()`, `ima_file_mmap()`, `ima_file_mprotect()`, `ima_read_file()`, `ima_post_read_file()`, `ima_load_data()`, and `ima_post_load_data()`.
- Exported helpers `ima_file_hash()`, `ima_inode_hash()`, and `ima_measure_critical_data()` expose IMA hashes/buffer measurement to other kernel code.
- `read_idmap[]` maps `kernel_read_file_id` values to IMA hook IDs.
- `ima_hooks[]`, `ima_lsmid`, `ima_blob_sizes`, and `DEFINE_LSM(ima)` register the LSM.

## Control flow
Late init parses boot parameters, initializes template lists and hash choice, calls `ima_init()`, registers an LSM policy notifier, and updates policy flags. For file events, `process_measurement()` checks policy, allocates/locks the inode cache, handles read/write violations, clears stale flags on attribute/xattr/stacked-filesystem changes, reads IMA xattrs and optional modsig data, collects hashes, stores measurements, appraises, audits, applies allowed-algorithm checks, and enforces errors only when appraisal enforcement is active. File release detects last writer and updates `security.ima` if needed.

## Dependencies
The file depends on IMA API/appraisal/crypto/policy/template functions, EVM revalidation helpers, LSM hooks, kernel read/load hooks, module/kexec signature state, crashdump detection, xattrs, inode versioning, and current LSM subject properties.

## Integration points
The VFS, exec, mmap, kernel module/firmware/kexec loaders, key subsystem, and other kernel callers enter IMA through hooks registered here. EVM and IMA appraisal coordinate through xattr status and cache resets. Exported hash/critical-data functions are available to other kernel subsystems.

## Risks
`process_measurement()` has many state transitions; stale flags can skip appraisal or duplicate measurements if mishandled. `mprotect(PROT_EXEC)` cannot measure safely and therefore denies when appraisal policy requires it. Direct I/O, compressed module deferral, missing file descriptors for legacy loads, and untrusted/unverifiable filesystems are special cases with security impact.

## Test/build signals
Runtime tests should cover file open/read/exec/mmap/mprotect, kernel module/firmware/kexec reads, policy-driven measurement/appraisal/audit combinations, direct I/O, last-writer updates, and exported hash APIs. Initialization logs and securityfs measurement entries indicate successful LSM startup.
