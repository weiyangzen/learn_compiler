# Research: sources/linux/fs/ocfs2/dlm/dlmcommon.h

## Purpose
`dlmcommon.h` is the private shared contract for the OCFS2 DLM implementation. It defines DLM context state, lock resources, lock records, master-list entries, recovery state, network message formats, constants, flags, helper inlines, and cross-file function prototypes.

## Important APIs/Data Structures
- `struct dlm_ctxt` is the domain-wide DLM state: lockres/master hash tables, dirty/purge/AST/BAST/tracking lists, node maps, recovery context, worker/thread state, heartbeat callbacks, eviction callbacks, protocol versions, and reference/state fields.
- `struct dlm_lock_resource` represents a named lock resource with granted/converting/blocked lock lists, owner, state flags, LVB, refmap, recovery/dirty/tracking linkage, inflight counters, kref, spinlock, and waitqueue.
- `struct dlm_lock` represents a single lock request/holding. It embeds `struct dlm_migratable_lock`, list nodes, AST/BAST list nodes, lockres pointer, callbacks, lock status block, refcount, and pending flags.
- `struct dlm_master_list_entry` tracks mastery negotiation and migration votes/responses for a lock name.
- `struct dlm_recovery_ctxt` stores resources and node data involved in recovery of a dead node.
- Network message structs define payloads for mastery, lock create/convert/unlock, proxy AST, migration, join/exit, recovery, region, node info, and deref messages.
- Inline helpers cover hash bucket lookup, recovery-lock name test, LVB emptiness, list index mapping, lock cookie decoding, lock mode names, compatibility matrix, errno-to-DLM-status mapping, node bitmap iteration, and owner updates.

## Control Flow
- Domain code creates and registers `dlm_ctxt`, manages heartbeat callbacks, joins/exits domains, starts DLM worker/recovery threads, and handles protocol negotiation.
- Locking code creates or looks up `dlm_lock_resource`, attaches `dlm_lock` objects, moves locks among granted/converting/blocked lists, queues AST/BAST callbacks, and marks dirty resources for worker processing.
- Mastery code uses `dlm_master_list_entry` and message structs to decide resource owners, assert mastery, migrate lock resources, and clean up after node death.
- Recovery code uses recovery message formats and `dlm_recovery_ctxt` to request locks from surviving nodes, migrate lock resources, and finalize recovery.
- Network handlers declared in this header are registered against O2NET message ids so peers can process DLM protocol messages.

## Dependencies
- Depends on public DLM types and constants from `dlmapi.h`, O2CB node limits and heartbeat structures, O2NET payload size limits, Linux lists/hlist/krefs/spinlocks/waitqueues/workqueues/bitmaps, and OCFS2 on-disk/name length constants.
- Many prototypes are implemented across the DLM source set listed in the Makefile.

## Integration Points
- `dlmast.c`, `dlmlock.c`, `dlmunlock.c`, `dlmconvert.c`, `dlmmaster.c`, `dlmrecovery.c`, `dlmdomain.c`, `dlmthread.c`, and `dlmdebug.c` share these structures and prototypes.
- O2NET transport carries all message structs identified by the `DLM_*_MSG` enum.
- OCFS2 filesystem locking code reaches the DLM through public APIs, while this header coordinates the internal implementation.
- Heartbeat/node-manager integration feeds node-up/down and recovery paths.

## Risks
- This header is a high-coupling point: layout or semantic changes can break multiple DLM files and network protocol compatibility.
- Many structures are sent over the wire or copied into migration payloads, so endian annotations, padding, flexible arrays, and maximum lengths must remain consistent with O2NET payload limits.
- Lock resource state flags interact with recovery, migration, in-progress operations, and waiting logic; incorrect flag transitions can deadlock or grant incompatible locks.
- The lock compatibility matrix currently treats NL, PR, and EX only; unsupported modes must be filtered before this helper is relied on.
- Refcounts on lock resources, locks, MLEs, AST reservations, and inflight refs must be balanced across asynchronous workers and network handlers.

## Test/Build Signals
- Full DLM build coverage is required because this header is included by almost every DLM object.
- Protocol tests should validate message sizes stay within `O2NET_MAX_PAYLOAD_BYTES`, especially migration and proxy AST payloads with LVB data.
- Recovery and migration tests should stress owner changes, refmap updates, MLE lifecycle, lock list transitions, and node bitmap iteration.
- Static checks should pay special attention to endian conversions for every `__be*` field in network message structs.
