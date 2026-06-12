# Research: sources/linux/security/integrity/ima/ima_appraise.c

## Purpose
This file implements IMA appraisal: validating `security.ima` hashes/signatures, coordinating with EVM protection, enforcing appraisal policy, and protecting appraisal xattr changes.

## Important APIs/data structures
- `ima_appraise_parse_cmdline()` parses `ima_appraise=` modes when enabled.
- `is_ima_appraise_enabled()` reports enforce-mode appraisal.
- `ima_must_appraise()` checks current policy for appraisal/hash requirements.
- `ima_get_cache_status()` returns per-hook cached status.
- `ima_get_hash_algo()` derives the hash algorithm from IMA xattr/signature data.
- `ima_read_xattr()` reads `security.ima`.
- `ima_appraise_measurement()` is the main appraisal decision path.
- `ima_update_xattr()` recalculates and writes `security.ima` in fix/update paths.
- Appraisal LSM hooks protect setattr/xattr/ACL changes.

## Control flow
Appraisal first verifies EVM protection for `security.ima`, handles missing labels/new files, then validates xattr digest/signature or module-style appended signature. Signature validation can fall back to platform keyring for kexec kernels. Failure handling may fix the IMA xattr or EVM HMAC in fix mode, permits empty new signed files in narrow cases, audits failures, and updates per-hook cache status. Xattr hooks require `CAP_SYS_ADMIN` for `security.ima`, validate hash algorithms, and reset cached appraisal flags when relevant xattrs or ACLs change.

## Dependencies
The file depends on EVM APIs, integrity signature verification, modsig support, fs-verity signature types, policy state, audit, xattr VFS helpers, and secure boot state for boot-parameter restrictions.

## Integration points
`ima_main.c` calls `ima_appraise_measurement()`, `ima_must_appraise()`, `ima_update_xattr()`, and `ima_check_blacklist()`. EVM is consulted before trusting `security.ima`. The appraisal LSM hooks are registered from `init_ima_appraise_lsm()`.

## Risks
Mode handling is security-sensitive: secure boot blocks weakening boot parameters. Digest-vs-signature requirements vary by policy flags (`IMA_DIGSIG_REQUIRED`, `IMA_VERITY_REQUIRED`, `IMA_SIGV3_REQUIRED`). Hash algorithm allowlists can deny otherwise valid xattrs. Missing EVM labels can block appraisal unless fix mode succeeds.

## Test/build signals
Tests should cover valid/invalid hashes, v2/v3 signatures, fs-verity signatures, modsig fallback, missing HMAC, fix/log/enforce modes, xattr permission checks, hash algorithm allowlists, and secure-boot parameter behavior. Build inclusion depends on `CONFIG_IMA_APPRAISE`.
