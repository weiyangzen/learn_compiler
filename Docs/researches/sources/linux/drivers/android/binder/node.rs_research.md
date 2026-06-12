# Research: sources/linux/drivers/android/binder/node.rs

## Purpose
This file defines Binder nodes, the per-node refcount state machine, queued oneway transaction serialization, death notification objects, and freeze-listener attachment points. It is the core per-object state holder for exported Binder endpoints inside a `Process`.

## Important APIs/Data Structures
- `Node`: exported binder object identified by `(ptr, cookie)` and owned by a `Process`.
- `NodeInner`: protected by the owner process lock; holds strong/weak `CountState`, `DeliveryState`, oneway queue, death list, freeze list, active increment count, and reverse references.
- `DeliveryState`: tracks whether the node itself or a wrapper is already queued, and whether the queue reason is normal delivery, weak zero-to-one, or strong zero-to-one.
- `NodeRef`: per-remote-process ref holder; mirrors userspace-visible strong/weak handle counts and drops owner counts in `Drop`.
- `NodeDeath`: `DeliverToRead` work item for death-notification lifecycle.
- `NODE_LAYOUT`: offset table exported to C tracing helpers through `rust_binder.h`.

## Control Flow
Node creation happens through `Node::new`, but insertion into a process tree is orchestrated by `Process::get_node`. Once live, refcount changes flow through `update_refcount_locked` for ordinary transitions and `incr_refcount_allow_zero2one` for critical zero-to-one increments that must be delivered to the initiating thread.

If a zero-to-one strong increment cannot safely reuse the node's own queued work item, `incr_refcount_allow_zero2one_with_wrapper` uses `CritIncrWrapper` to queue a wrapper work item instead. `Node::do_work` and `NodeWrapper::do_work` both converge into `do_work_locked`, which computes what `BR_INCREFS`, `BR_ACQUIRE`, `BR_RELEASE`, or `BR_DECREFS` commands userspace must see and may remove the node from its owner's tree when no refs remain.

Oneway transactions are serialized per target node. `submit_oneway` either pushes directly to the process or appends to `oneway_todo`; `pending_oneway_finished` advances the next queued transaction after the previous async buffer is freed. `take_outdated_transaction` supports replacing queued async work when the new transaction supersedes an older one.

Death notifications are represented by `NodeDeath`. Registration inserts the object into the owning node's `death_list`. `set_dead`, `set_cleared`, and `set_notification_done` update internal flags and queue work when needed. `NodeDeath::do_work` emits either `BR_DEAD_BINDER` or `BR_CLEAR_DEATH_NOTIFICATION_DONE`, and delivered notifications are tracked in the target `Process`.

Freeze support is lighter here: the node stores a `freeze_list` of interested processes and exposes add/remove/access helpers used by `freeze.rs`.

## Dependencies
- Depends on `Process` and `ProcessInner` for locking, scheduling, removal from node trees, and process work queues.
- Uses `Thread` for thread-local delivery of critical increments.
- Uses `Transaction` and transaction replacement predicates for oneway queue handling.
- Uses `defs` for all Binder BR command constants and payload semantics.
- Exposes offsets consumed by `rust_binder.h` and `rust_binder_events.h`.

## Integration Points
- `Process::get_node`, `insert_or_update_handle`, `update_ref`, and death-registration paths all operate on this file's types.
- `freeze.rs` calls `add_freeze_listener`, `remove_freeze_listener`, and `freeze_list`.
- `rust_binder_events.h` extracts debug IDs, pointer values, and transaction target-node metadata using layout data derived here.
- Debug views in `rust_binder_main.rs` call `full_debug_print`.

## Risks
- Refcount delivery ordering is subtle. `active_inc_refs` and `DeliveryState` prevent user-visible reorderings, but bugs here would produce mismatched `BR_*REFS` or use-after-release behavior.
- The wrapper fallback for strong zero-to-one increments is correctness-critical because work must remain associated with the right initiating thread.
- The node uses the owner process lock as its main synchronization domain; any future lock-order changes would need to preserve the current assumptions used by transaction, death, and freeze paths.
- `release` and `pending_oneway_finished` must cooperate with process death, otherwise queued async work can leak or be delivered after teardown.

## Test/Build Signals
- Build signals include `NODE_LAYOUT` consumption by C trace helpers and re-export of `CritIncrWrapper`.
- Runtime signals should include correct refcount BR traffic, ordered oneway transaction delivery, and correct death notification completion semantics.
- High-value tests are zero-to-one strong/weak races, manager node refcount forcing, async queue replacement, and handle teardown with active death registration.
