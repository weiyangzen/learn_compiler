# Research: sources/linux/fs/btrfs/delayed-ref.h

## Purpose
This header defines the delayed extent-reference model used by Btrfs transactions. It describes the queued ref actions, per-extent head records, individual ref nodes, generic ref input structure, reservation sizing helpers, and exported operations for adding, selecting, finding, and destroying delayed refs.

## Important APIs and Data Structures
`enum btrfs_delayed_ref_action` describes add, drop, new extent, and head update actions. `struct btrfs_delayed_ref_node` stores one data or tree backref change. `struct btrfs_delayed_ref_head` stores per-extent locking, net ref mods, extent ops, reserved bytes, qgroup-relevant flags, and a rbtree of ref nodes. `struct btrfs_delayed_ref_root` owns the transaction-wide xarrays and counters. `struct btrfs_ref` is the caller-facing description of a data or metadata reference operation. Inline helpers compute delayed-ref and csum reservation sizes, allocate/free extent ops, identify owner and offset fields, and derive on-disk backref key types.

## Control Flow
Callers fill a `struct btrfs_ref`, initialize its data or tree-specific fields, and pass it to add APIs. Delayed-ref runners select heads from `btrfs_delayed_ref_root`, lock them, merge compatible refs, select individual refs, and finally delete or unselect heads as processing completes.

## Dependencies
The header depends on Linux refcounts, lists, rbtrees, mutexes, spinlocks, slab allocation, UAPI Btrfs tree key constants, and Btrfs filesystem/block-reservation helpers from `fs.h` and `messages.h`.

## Integration Points
Extent allocation/free code includes this header to queue backref work. Transaction commit code relies on selection and destruction helpers. Qgroup and checksum accounting use head state such as `is_data`, `pending_csums`, and `qgroup_to_skip`. Metadata reservation code uses `btrfs_calc_delayed_ref_bytes()` and `btrfs_calc_delayed_ref_csum_bytes()`.

## Risks
The exported structures require strict locking: delayed-ref root fields are protected by `delayed_ref_root::lock`, while each head has its own mutex and spinlock. Inline key-type derivation assumes `struct btrfs_ref::type` has been initialized consistently with data/tree union fields. Reservation helper changes can alter transaction commit ENOSPC behavior.

## Test and Build Signals
Build signals include mismatches between delayed-ref structures and extent-tree or transaction users. Runtime signals include successful delayed-ref processing under snapshots, reflinks, extent frees, qgroup accounting, and transaction abort injection without leaks or corrupted backrefs.
