# Research: sources/linux/block/blk-throttle.h

## Purpose
`blk-throttle.h` is the internal interface and data model for the block throttling subsystem. It defines the queueing structures used by hierarchical throttling, the per-cgroup state shape, and the inline gatekeepers that decide whether a bio should enter `blk-throttle.c`.

## Important APIs/data structures
- `struct throtl_qnode`: per-source queue node that keeps bios separated by origin and by BPS-vs-IOPS stage. This is central to fairness because it prevents one child or local source from monopolizing redispatch.
- `struct throtl_service_queue`: embedded both in `throtl_data` and in every `throtl_grp`. It contains queued qnodes, queued counts split by read/write and BPS/IOPS, an RB tree of pending children ordered by dispatch time, and a `pending_timer`.
- `enum tg_state_flags`: state bits such as `THROTL_TG_PENDING`, `THROTL_TG_WAS_EMPTY`, `THROTL_TG_IOPS_WAS_EMPTY`, and `THROTL_TG_CANCELING`.
- `struct throtl_grp`: blkcg policy payload for a queue/cgroup pair. Important members are:
  - `pd`: `blkg_policy_data` header.
  - `service_queue`.
  - `qnode_on_self[]` and `qnode_on_parent[]` for fair local-vs-child and sibling-vs-parent competition.
  - limits: `bps[]`, `iops[]`, `has_rules_bps[]`, `has_rules_iops[]`.
  - accounting/slice state: `bytes_disp[]`, `io_disp[]`, `slice_start[]`, `slice_end[]`, `last_check_time`.
  - statistics: `stat_bytes`, `stat_ios`.
- `blkcg_policy_throtl`: extern declaration of the blkcg policy instance.
- Conversion helpers:
  - `pd_to_tg()`
  - `blkg_to_tg()`
- Runtime API:
  - `blk_throtl_exit()`
  - `blk_throtl_cancel_bios()`
  - `__blk_throtl_bio()`
  - `blk_throtl_activated()`
  - `blk_should_throtl()`
  - `blk_throtl_bio()`

## Control flow
- `blk_throtl_activated()` is the fast activation test. It requires `q->td` to be present and `blkcg_policy_enabled()` to confirm that the queue has the throttling policy enabled.
- `blk_should_throtl()` performs the cheap path classification before calling into the heavier runtime:
  - fetches the `throtl_grp` from `bio->bi_blkg`,
  - updates v1 statistics (`BIO_CGROUP_ACCT`, `stat_bytes`, `stat_ios`) when not on the default hierarchy,
  - returns true if any IOPS rule applies or if a BPS rule applies and the bio has not already passed the BPS stage.
- `blk_throtl_bio()` is the final public inline wrapper used by block submission code. It returns immediately when throttling is inactive or unnecessary, otherwise delegates to `__blk_throtl_bio()`.
- When `CONFIG_BLK_DEV_THROTTLING` is disabled, the header turns all entry points into no-op stubs so callers do not need their own config guards.

## Dependencies
- `blk-cgroup-rwstat.h` for statistics types and helpers.
- Generic block cgroup types like `struct blkcg_gq` and `struct blkg_policy_data`.
- Bio metadata fields and flags (`bio->bi_blkg`, `BIO_BPS_THROTTLED`, `BIO_CGROUP_ACCT`).
- Queue state from `struct request_queue` (`q->td`).

## Integration points
- Included by `blk-throttle.c` itself and by other block-layer code that needs the throttling decision wrapper.
- The `struct throtl_grp` layout is shared with blkcg policy allocation/free code in `blk-throttle.c`.
- The `blk_should_throtl()` inline is the bridge between generic bio submission and the throttling engine.
- Compile-time stubs make this header the stable contract regardless of kernel config.

## Risks
- The fairness and lifetime guarantees depend on the exact semantics described in the header comments. In particular, qnode activation/deactivation is tied to `blkg` refcount pinning; changing the queue topology without preserving that contract would risk use-after-free bugs.
- The header bakes in cgroup v1 vs default-hierarchy behavior in `blk_should_throtl()`. A caller that assumes stats are always updated the same way will misread results.
- Since `blk_throtl_activated()` keys off both `q->td` and policy enablement, any queue state transition that partially updates one without the other would confuse hot-path callers.

## Test/build signals
- Build gating is explicit: `#ifndef CONFIG_BLK_DEV_THROTTLING` provides no-op wrappers, so both enabled and disabled configurations are expected to compile cleanly.
- The header comments themselves are strong design signals, especially around starvation avoidance and reference-count pinning.
- Runtime-visible behavior is exposed indirectly through cgroup controls and accounting, while this header exposes the guard conditions that determine whether those paths are even reached.
