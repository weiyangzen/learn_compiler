# Research: sources/linux/drivers/scsi/lpfc/lpfc_vmid.c

## Purpose
`lpfc_vmid.c` manages VMID lookup, allocation, registration initiation, I/O tagging, and reinitialization for lpfc virtual ports. VMID maps a host-provided UUID-like identifier to a Fibre Channel application ID or priority-tag CS_CTL value so I/O can carry virtualization identity metadata.

## Important APIs/Data Structures
`lpfc_get_vmid_from_hashtable()` searches `vport->hash_table` for an `lpfc_vmid` whose `host_vmid` matches a 16-byte VM identifier. `lpfc_vmid_hash_fn()` computes a case-insensitive hash masked by `LPFC_VMID_HASH_MASK`. `lpfc_vmid_get_appid()` is the main exported lookup/register path used during I/O preparation. `lpfc_reinit_vmid()` resets a vport VMID table and removes all hash nodes after login changes.

The file manipulates `struct lpfc_vmid` entries stored in `vport->vmid`, using flags such as `LPFC_VMID_SLOT_FREE`, `LPFC_VMID_SLOT_USED`, `LPFC_VMID_REGISTERED`, `LPFC_VMID_REQ_REGISTER`, and `LPFC_VMID_DE_REGISTER`. It updates `io_rd_cnt`, `io_wr_cnt`, `host_vmid`, `vmid_len`, `delete_inactive`, and per-CPU `last_io_time`. Tags are returned through `union lpfc_vmid_io_tag`.

## Control Flow
`lpfc_vmid_get_appid()` first gates priority-tag operation on QFPA completion; if QFPA still needs worker handling it sets `WORKER_CHECK_VMID_ISSUE_QFPA` and returns `-EAGAIN`. It hashes the UUID and takes a read lock to find an existing entry. Registered entries are immediately used via `lpfc_vmid_update_entry()`, which writes app ID or CS_CTL into the tag, increments read/write counters based on DMA direction, and records a per-CPU timestamp.

If an entry exists but is registering or deregistering, the function returns `-EBUSY`. If no usable entry exists, it upgrades to the write lock, rechecks for races, finds a free slot below `max_vmid`, adds it to the hash table, copies the UUID, initializes counters/flags, optionally assigns a CS_CTL value, and allocates per-CPU timestamp storage. It then drops the lock and registers the VMID with firmware/fabric using either `lpfc_vmid_uvem()` for priority tags or `lpfc_vmid_cmd(... SLI_CTAS_RAPP_IDENT ...)` for app-header mode. On success it increments `cur_vmid_cnt`, marks request-register state, and starts the inactive VMID timer once; on failure it removes the hash node, frees per-CPU storage, and returns `-EIO`.

`lpfc_reinit_vmid()` clears all slots, zeroes timestamps, resets counters, and deletes all hash entries under the write lock.

## Dependencies
The code depends on Linux hash table helpers, rwlocks, per-CPU allocation, jiffies/timers, DMA direction values, and lpfc state from `lpfc_hba`, `lpfc_vport`, and VMID helper routines declared in lpfc headers. It includes SCSI FC transport headers and lpfc hardware/discovery/core headers.

## Integration Points
The primary integration point is I/O submission: callers ask for a VMID tag before building WQEs/IOCBs. Fabric registration integrates with CT/app ID commands and UVEM priority-tag operations. The inactive polling timer is owned by the physical HBA/vport state and is enabled on first registration request. Reinitialization is tied to FLOGI/login completion or vport reset paths.

## Risks
The code mixes read-lock fast paths with write-lock allocation paths, so double-checking prevents duplicate entries but must stay consistent with all flag transitions. `strlen(uuid)` is used while matching only the first 16 bytes in lookup, so callers must provide properly bounded VMID strings. Per-CPU timestamp allocation uses `GFP_ATOMIC`; allocation failure has rollback logic, but `free_percpu()` does not null `last_io_time` in the failure path. Registration is asynchronous from the table insertion perspective, so callers can see `-EBUSY` until completion updates flags.

## Test/Build Signals
Build signals require lpfc VMID-related declarations to match this file. Runtime signals include successful first-I/O VMID registration, subsequent I/O using the existing tag without re-registering, `-EAGAIN` behavior while QFPA is pending, inactive timer activation only once, and clean table reset after login changes with no stale hash entries.
