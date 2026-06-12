# Research: sources/linux/security/integrity/ima/ima_api.c

## Purpose
This file implements core IMA APIs for allocating template entries, collecting measurements, storing measurements, adding violations, resolving policy actions, auditing hashes, and formatting paths.

## Important APIs/data structures
- `ima_alloc_init_template()` builds a template entry from event data and a template descriptor.
- `ima_store_template()` hashes template fields, stores the entry, and extends the selected PCR.
- `ima_add_violation()` records ToMToU/open-writer violations as invalidating measurements.
- `ima_get_action()` maps policy state and hook context to action flags.
- `ima_collect_measurement()` hashes file data, buffer data, or fs-verity digest into `iint->ima_hash`.
- `ima_store_measurement()` creates and stores normal file measurement entries.
- `ima_audit_measurement()` emits audit records with hash algorithm and digest.
- `ima_d_path()` obtains a stable path string for logs and templates.

## Control flow
Measurement collection checks for modsig collection, avoids recomputing when already collected, stores change-cookie or i_version metadata, initializes hash memory, hashes fs-verity/buffer/file data, and audits failures. Store paths allocate template data, calculate template digests, add entries through the queue layer, and set `IMA_MEASURED` plus measured PCR bits on success or duplicate. Policy action retrieval masks possible actions by current policy flags before matching rules.

## Dependencies
The file depends on template fields, TPM bank count, queue insertion, policy matching, crypto helpers, VFS stat/change-cookie APIs, fs-verity, EVM xattr data, and integrity audit.

## Integration points
`ima_main.c` calls these APIs for all LSM hooks. `ima_init.c` uses template allocation/storage for boot aggregate. Appraisal consumes `iint->ima_hash` populated here.

## Risks
Hash failures on direct I/O are specially tolerated in some paths but audited. Filesystems without reliable change detection can force remeasurement. Template allocation uses flexible arrays and per-field initialization, so field failures must free partially initialized entries.

## Test/build signals
Runtime signals include measurement-list entries, PCR extension success, audit records for hashing errors or violations, and correct `runtime_measurements_count`. Tests should cover file, buffer, fs-verity, duplicate-PCR, and modsig-template cases.
