# Research: sources/linux/security/integrity/ima/ima_queue.c
## Purpose
This file maintains IMA's append-only measurement list, digest hash table, aggregate PCR extension flow, kexec serialization size accounting, and reboot-time measurement suspension.

## Important APIs/Data Structures
- `LIST_HEAD(ima_measurements)` stores all measurement queue entries.
- `struct ima_h_table ima_htable` deduplicates measurements by digest hash bucket and PCR.
- `ima_add_template_entry()` appends a new template entry and extends the TPM PCR.
- `ima_restore_measurement_entry()` appends restored kexec entries without PCR extension.
- `ima_get_binary_runtime_size()` returns the serialized runtime list size including the kexec header.
- `ima_init_digests()` preallocates violation digests filled with `0xff` for each TPM bank.

## Control Flow
`ima_add_template_entry()` locks `ima_extend_list_mutex`, rejects new measurements after suspension, optionally detects duplicate digest/PCR pairs, appends the entry through `ima_add_digest_entry()`, and extends the configured PCR. Violation entries use the preallocated all-ones digests to invalidate PCR state. Reboot notification marks measurements suspended and optionally records a kexec event before TPM shutdown.

## Dependencies
The file depends on TPM PCR APIs, IMA hash algorithm globals, template entry structures from `ima.h`, integrity audit helpers, RCU list primitives, and reboot notifier infrastructure. Kexec size accounting is enabled by `CONFIG_IMA_KEXEC`; hash-table deduplication is disabled by `CONFIG_IMA_DISABLE_HTABLE`.

## Integration Points
Measurement callers use `ima_add_template_entry()` after collecting template data. Kexec restore code in `ima_template.c` calls `ima_restore_measurement_entry()`. The IMA filesystem and kexec code can query `ima_get_binary_runtime_size()`. Audit records are emitted for add, duplicate, suspended, allocation, and TPM communication outcomes.

## Risks
The list and PCR extension must remain atomic relative to each other; bypassing `ima_extend_list_mutex` can desynchronize logs and PCRs. Duplicate detection only considers the selected IMA hash algorithm and PCR. Measurements are intentionally refused after reboot suspension, which can surprise late callers. TPM failures are audited but entries may already be appended.

## Test/Build Signals
Expected signals include no duplicate list entries for repeated non-violation measurements, valid PCR extension calls when a TPM is present, clean behavior without a TPM, kexec runtime size growth under `CONFIG_IMA_KEXEC`, and audit messages for duplicate, suspended, ENOMEM, and TPM error paths.
