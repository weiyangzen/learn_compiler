# Research: sources/linux/fs/ocfs2/dlm/dlmapi.h

## Purpose
`dlmapi.h` defines the external OCFS2 DLM API contract. It exposes lock status values, lock modes, caller-visible lock status blocks, lock/unlock entry points, domain registration, lock printing, and eviction callback registration.

## Important APIs/Data Structures
- `enum dlm_status` is the DLM return/status namespace, covering success, denial, unsupported modes, bad arguments, recovery/migration conditions, forwarding, timeout, version conflict, and upper-bound validation.
- `dlm_errname()` maps status values to names; `dlm_error()` logs selected statuses using mask logging.
- `struct dlm_lockstatus` is the caller-visible lock status block: `status`, `flags`, opaque `lockid`, and 64-byte LVB.
- Lock modes are `LKM_NLMODE`, `LKM_PRMODE`, and `LKM_EXMODE` as the supported core modes, with unsupported compatibility names retained.
- Lock flags include public request flags (`LKM_VALBLK`, `LKM_NOQUEUE`, `LKM_CONVERT`, `LKM_UNLOCK`, `LKM_CANCEL`, `LKM_INVVALBLK`, `LKM_FORCE`) and internal extension flags (`LKM_MIGRATION`, `LKM_PUT_LVB`, `LKM_GET_LVB`, `LKM_RECOVERY`).
- Callback typedefs define AST, BAST, and unlock AST signatures.
- Public functions include `dlmlock()`, `dlmunlock()`, `dlm_register_domain()`, `dlm_unregister_domain()`, `dlm_print_one_lock()`, and eviction callback helpers.

## Control Flow
- A filesystem registers a DLM domain with a domain string, key, and filesystem locking protocol version, then obtains a `struct dlm_ctxt`.
- Callers request or convert locks through `dlmlock()` and receive completion through AST callbacks and updates in `dlm_lockstatus`.
- Callers release/cancel locks through `dlmunlock()` with an unlock AST callback.
- Eviction callbacks can be set up, registered on a domain, and unregistered when no longer needed.

## Dependencies
- Relies on opaque `struct dlm_lock` and `struct dlm_ctxt`; implementation details are in internal DLM files.
- Uses `struct list_head` for eviction callback linkage and mask logging through `dlm_error()`.
- LVB length is fixed by `DLM_LVB_LEN` and must match internal DLM structures and network messages.

## Integration Points
- OCFS2 lock glue uses this API to map filesystem locks onto cluster DLM locks.
- DLM domain registration integrates with cluster membership and protocol negotiation code.
- Eviction callbacks notify higher layers about node eviction or lock manager events.

## Risks
- `enum dlm_status` comments require synchronized updates with debug printing code; adding statuses without updating name tables can degrade diagnostics.
- Many flag values are reserved or unsupported; callers using unsupported flags may receive errors or undefined behavior.
- `struct dlm_lockstatus` comments limit caller access to `lvb` and `status`; depending on internal fields would couple callers to implementation details.
- Internal extension flags live in the same flag word as public API flags, so validation must prevent external misuse.

## Test/Build Signals
- Builds should catch prototype mismatches between this API and DLM implementation files.
- API tests should cover lock grant, noqueue denial, convert, unlock, LVB get/put behavior, bad mode/flags, and recovery/migration status propagation.
- Protocol/domain tests should cover version negotiation through `struct dlm_protocol_version`.
