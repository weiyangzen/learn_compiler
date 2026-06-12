# Research: sources/linux/fs/xfs/xfs_log_priv.h

## Purpose
`xfs_log_priv.h` defines the private in-memory log manager and CIL contracts shared by `xfs_log.c`, `xfs_log_cil.c`, and recovery internals. It contains log vector structures, iclog state, ticket/grant state, CIL context state, core `struct xlog`, operational flags, internal function prototypes, and low-level helpers for LSN math, memory allocation, log space accounting, and cycle-data access.

## Important APIs/data structures
- `struct xfs_log_iovec` describes one typed log region: address, byte length, and region type.
- `struct xfs_log_vec` owns the formatted iovec array/buffer for one log item in the CIL, including ordering, owner item, byte accounting, buffer usage, and allocation size.
- `enum xlog_iclog_state` defines the iclog lifecycle: `ACTIVE`, `WANT_SYNC`, `SYNCING`, `DONE_SYNC`, `CALLBACK`, and `DIRTY`.
- `XLOG_ICL_NEED_FLUSH` and `XLOG_ICL_NEED_FUA` request cache flush and stable-write semantics for an iclog.
- `struct xlog_ticket` tracks reservation wait queue linkage, owner task, transaction id, reference count, current/unit reservations, original/current counts, permanent-reservation flag, and reserved iclog header count.
- `struct xlog_in_core` is an in-core log buffer with wait queues, ring links, log backpointer, size/offset/state/flags, payload/header storage, callbacks, refcount, semaphore, I/O completion work, BIO, and BIO vectors.
- `struct xfs_cil_ctx`, `struct xlog_cil_pcp`, and `struct xfs_cil` model checkpoint contexts, per-CPU CIL aggregation, push work, sequence numbers, committing contexts, wait queues, and CIL thresholds.
- `struct xlog_grant_head` and `struct xlog` hold grant accounting, AIL/CIL pointers, log geometry, background work, opstate bits, iclog ring state, tail LSN, recovery LSN, and roundoff configuration.
- Inline helpers include `xlog_recovery_needed`, `xlog_in_recovery`, `xlog_is_shutdown`, `xlog_shutdown_wait`, `xlog_crack_atomic_lsn`, `xlog_assign_atomic_lsn`, `xlog_lsn_sub`, `xlog_valid_lsn`, `xlog_kvmalloc`, `xlog_item_space`, and `xlog_cycle_data`.
- Internal prototypes expose recovery, checksum, ticket allocation, write paths, iclog state release/switch, CIL init/commit/force/destroy, and grant-space return helpers.

## Control flow
The header encodes the state model used by the implementation files. A transaction obtains an `xlog_ticket`, formats items into `xfs_log_vec`/`xfs_log_iovec` buffers, attaches them to a `xfs_cil_ctx`, and eventually the CIL writes those vectors through `xlog_write`. `xlog_write` consumes `xlog_in_core` buffers from the `struct xlog` ring, moves them through `ACTIVE` to `WANT_SYNC`, `SYNCING`, `DONE_SYNC`, `CALLBACK`, `DIRTY`, and back to `ACTIVE`, and uses callback lists to complete checkpoint contexts after I/O.

Grant-space flow is represented by the two `xlog_grant_head` instances in `struct xlog`: one for reservation space and one for write space. Ticket reservation/regrant/ungrant code updates these heads and wakes waiters when AIL/head/tail movement makes space available.

CIL flow is represented by `struct xfs_cil`: transaction commits update the current `xc_ctx` under `xc_ctx_lock`, per-CPU CIL records aggregate into the context during push, push work switches to a new context and appends the old context to `xc_committing`, force paths wait on `xc_start_wait` and `xc_commit_wait`, and iclog callbacks remove committed contexts.

The helper flow for LSN validation samples `l_curr_cycle` and `l_curr_block` without locking first, then falls back to `l_icloglock` if an LSN appears ahead of the current head. Atomic LSN helpers avoid tearing cycle/block values. `xlog_lsn_sub` computes log-space distance with wrap handling.

## Dependencies
This header depends on private and on-disk XFS log format structures, XFS extent busy tracking, AIL and transaction item types, Linux list/waitqueue/spinlock/rwsem/atomic/workqueue/BIO primitives, cpumasks, cacheline alignment annotations, allocation helpers, CRC/log record definitions, and LSN macros from shared XFS headers.

## Integration points
`xfs_log.c` owns most `struct xlog` and `struct xlog_in_core` state transitions and grant accounting. `xfs_log_cil.c` owns `struct xfs_cil`, `struct xfs_cil_ctx`, per-CPU CIL state, and log-vector formatting. Recovery code uses the recovery prototypes and checksum helper. Transaction and item code indirectly depend on `struct xfs_log_vec`, `struct xfs_log_iovec`, ticket behavior, and CIL APIs. Metadata verifier code depends on `xlog_valid_lsn` through `xfs_log_check_lsn`.

## Risks
Because this is a private shared contract, small layout or semantic changes can break lock ordering, cacheline assumptions, reservation accounting, or callback lifetime rules across multiple implementation files. `xlog_valid_lsn` relies on the write ordering between `l_curr_block` and `l_curr_cycle`; changing update order in the implementation can create false verifier results. `xlog_kvmalloc` deliberately loops until allocation succeeds and assumes callers are in a NOFS-safe context, so misuse can worsen reclaim behavior. CIL space limit macros encode recovery and memory-pinning constraints; changing them affects checkpoint size, latency, and deadlock risk. On-disk region and cycle-data helpers must remain consistent with log recovery expectations.

## Test/build signals
Build coverage requires compiling `fs/xfs` because this header is included by the core log, CIL, and recovery sources. Runtime signals include log force/recovery, CIL push, reservation pressure, metadata verifier LSN checks, log wrap, external-log flush, shutdown, and low-memory CIL workloads. Debug and lockdep builds are especially valuable because many invariants are enforced by assertions, wait-queue lock annotations, cacheline-separated hot fields, and iclog/CIL state transitions.
