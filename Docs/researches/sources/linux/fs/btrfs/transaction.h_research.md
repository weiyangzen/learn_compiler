# Research: sources/linux/fs/btrfs/transaction.h

## Purpose

This header declares the Btrfs transaction data model and public transaction API. It defines transaction states, transaction type flags, the per-transaction object, the per-caller transaction handle, pending snapshot metadata, small inline helpers, abort plumbing, and prototypes implemented by `transaction.c`.

## Important APIs/Data Structures

- `enum btrfs_trans_state` defines the transaction lifecycle: running, commit preparation/start/doing, unblocked, super committed, completed, and max.
- `struct btrfs_transaction` stores the transaction id, external/total writer counts, reference count, state, abort status, dirty/pinned extent trees, pending snapshots, device updates, commit-root switch list, dirty/io/deleted block group lists, dropped roots, delayed refs, wait queues, and owning `fs_info`.
- Transaction type bits distinguish start, attach, join, no-lock join, dummy, and no-start join. `TRANS_START`, `TRANS_ATTACH`, `TRANS_JOIN`, `TRANS_JOIN_NOLOCK`, `TRANS_JOIN_NOSTART`, and `TRANS_EXTWRITERS` encode common combinations.
- `struct btrfs_trans_handle` is the caller-facing handle. It tracks transaction id, reserved metadata bytes, delayed-ref/chunk reservations, delayed-ref update counts, block reservation pointers, pending snapshot, refcount, type, abort state, flags for csums/chunk allocation/relocation/fsync, local delayed-ref reserve, and writeback-inhibited extent buffers.
- `struct btrfs_pending_snapshot` carries the dentry, parent inode, source root, new root item/root, qgroup inherit data, path, block reservation, error, anonymous device number, readonly flag, and list linkage for commit-time snapshot creation.

## Control Flow

- Callers include this header to start, join, attach, end, throttle, or commit transactions through the declared APIs.
- Inline helpers update transaction-coupled inode state, set or clear a qgroup id to skip in delayed refs, and decide whether a transaction abort should print a stack trace.
- `TRANS_ABORTED()` provides lockless abort checks using `READ_ONCE()` for either a `struct btrfs_transaction` or `struct btrfs_trans_handle`.
- `btrfs_abort_transaction()` wraps `__btrfs_abort_transaction()`, marks the first filesystem-wide abort, conditionally emits a warning with stack trace, and passes source function/line information to the cold abort implementation.
- Transaction users rely on the prototypes here to coordinate lifecycle operations while the actual state transitions and cleanup are implemented in `transaction.c`.

## Dependencies

- The header depends on Linux atomic, refcount, list, time, mutex, wait queue, and xarray types.
- It includes Btrfs inode and delayed-ref definitions because transaction structures embed inode-related helpers, delayed-ref roots, and delayed reservations.
- It forward-declares `dentry`, `inode`, `btrfs_fs_info`, `btrfs_root_item`, `btrfs_root`, and `btrfs_path` to avoid heavier includes for pointer-only fields.
- It uses Btrfs qgroup, root logging, fs state, and error-handling concepts through included types and macros.

## Integration Points

- This header is the contract between transaction callers throughout Btrfs and the transaction implementation in `transaction.c`.
- Filesystem mutation paths use `struct btrfs_trans_handle` fields for block reservation selection, delayed-ref accounting, chunk metadata reservation, qgroup behavior, and fsync-specific commit behavior.
- Snapshot ioctl and subvolume code communicate deferred snapshot creation through `struct btrfs_pending_snapshot`.
- Abort integration ties local transaction errors to filesystem-wide read-only/error state through `btrfs_abort_transaction()` and `__btrfs_abort_transaction()`.

## Risks

- The structures are shared across many subsystems; changing fields or semantics can break transaction reservation, qgroup accounting, snapshot creation, delayed refs, or commit synchronization.
- `aborted` fields are intentionally lockless and require `READ_ONCE()`/`WRITE_ONCE()` discipline.
- Type bits control writer counters and blocked transaction behavior; misclassifying a transaction as external, join-only, or freezable can cause deadlocks or missed commits.
- The qgroup skip helpers assume balanced set/clear calls and warn if nested or missing state is detected.

## Test/Build Signals

- Build signal: any transaction API signature or structure layout change will surface across many Btrfs translation units that include this header.
- Runtime signal: correct usage is visible through balanced transaction start/end/commit paths, clean abort propagation, and absence of WARNs from qgroup skip helpers or abort stack policy.
- Self-test signal: dummy transactions in Btrfs tests use `struct btrfs_trans_handle` and `btrfs_init_dummy_trans()`-style setup to exercise internal tree operations without full commit machinery.
- Failure signal: transaction abort warnings, unexpected `TRANS_ABORTED()` results, writer-count hangs, or refcount/list warnings in transaction teardown indicate contract violations.
