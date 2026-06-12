# Research: sources/linux/security/integrity/ima/ima_crypto.c

## Purpose
This file initializes IMA hash transforms and calculates file, buffer, template-entry, and boot-aggregate digests.

## Important APIs/data structures
- `ima_init_crypto()` allocates the default shash transform and builds `ima_algo_array` for TPM banks plus required extra slots.
- `ima_calc_file_hash()` hashes an entire file, reopening read-only if necessary.
- `ima_calc_buffer_hash()` hashes an in-memory buffer.
- `ima_calc_field_array_hash()` computes template digests for SHA1 and TPM banks.
- `ima_calc_boot_aggregate()` reads TPM PCRs and hashes them into the boot aggregate.
- Globals `ima_sha1_idx`, `ima_hash_algo_idx`, `ima_extra_slots`, and `ima_algo_array` describe available digest slots.

## Control flow
Initialization allocates the configured default hash, maps TPM bank algorithms, ensures SHA1 and default hash slots exist, and allocates transforms for supported banks. File hashing rejects `O_DIRECT`, reads page-sized chunks with `integrity_kernel_read()`, and finalizes the digest. Template hashing includes field lengths for non-legacy templates and handles legacy `ima` name padding. Boot aggregate selection prefers the configured algorithm, then SHA256, then SHA1.

## Dependencies
The file depends on Linux crypto shash APIs, TPM bank metadata and PCR reads, file/inode helpers, shared integrity reads, and hash algorithm tables.

## Integration points
`ima_api.c` uses file/buffer/template hash helpers. `ima_init.c` calls `ima_init_crypto()` and `ima_calc_boot_aggregate()`. `ima_fs.c` uses algorithm indices to expose per-bank measurement files.

## Risks
Unsupported TPM algorithms get padded SHA1 template digests. Missing SHA1 transform is fatal because legacy measurement compatibility requires it. Direct I/O hashing returns `-EINVAL`, with higher layers deciding whether policy permits it.

## Test/build signals
Runtime signals include allocation logs for the default hash and errors for missing transforms. Tests should check file hashes, buffer hashes, template list digests across TPM banks, no-TPM behavior, and boot aggregate generation.
