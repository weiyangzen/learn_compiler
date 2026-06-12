# Research: sources/linux/security/integrity/ima/ima.h

## Purpose
This header defines IMA's internal contracts: measurement templates, per-inode cache state, policy/appraisal flags, hook identifiers, and cross-file function prototypes.

## Important APIs/data structures
- `struct ima_iint_cache` stores hash data, action/done flags, per-hook appraisal status, measured PCRs, atomic change flags, and real-inode metadata.
- Template structures include `ima_event_data`, `ima_field_data`, `ima_template_field`, `ima_template_desc`, `ima_template_entry`, and `ima_queue_entry`.
- `struct ima_kexec_hdr` describes serialized measurement-list handoff data.
- Action flags include `IMA_MEASURE`, `IMA_APPRAISE`, `IMA_AUDIT`, `IMA_HASH`, subaction appraisal flags, and nonaction rule flags.
- `enum ima_hooks` names all policy hook contexts, including file, mmap, bprm, module, firmware, kexec, key, critical data, and setxattr checks.
- Inline helpers access the IMA pointer stored in the LSM inode blob.

## Control flow
The header maps hook enum values to measurement strings and provides stubs for optional features when their configs are disabled. It establishes flag transition meanings used by `ima_main.c`, `ima_api.c`, and `ima_appraise.c`.

## Dependencies
It depends on core kernel types, crypto/hash metadata, TPM structures, audit, filesystem/security headers, and shared integrity definitions.

## Integration points
All IMA files include this header. It also bridges to EVM through `evm_ima_xattr_data`, to LSM policy through filter-rule wrappers, and to key/kexec/modsig optional code through prototypes or stubs.

## Risks
The flag model is dense: action flags, done flags, subaction flags, and atomic change flags interact heavily. Incorrect bit operations can skip measurement, reuse stale appraisal, or force unnecessary reappraisal. Blob access assumes `ima_blob_sizes` has been registered before inode security allocation.

## Test/build signals
Build signals are clean compilation across many optional configurations. Runtime validation should observe correct cache behavior for file, mmap, bprm, read, and creds appraisal statuses and correct template serialization through securityfs.
