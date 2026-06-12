# Research: sources/linux/drivers/android/binder/node/wrapper.rs

## Purpose
This file implements a small wrapper work item used when a strong zero-to-one node refcount increment cannot be safely delivered by queuing the node directly. It preserves thread-affinity and delivery ordering for critical increment notifications.

## Important APIs/Data Structures
- `CritIncrWrapper`: preallocates an uninitialized `UniqueArc<MaybeUninit<DTRWrap<NodeWrapper>>>` so callers can allocate outside hot locks.
- `NodeWrapper`: private wrapper containing `DArc<Node>`.
- `CritIncrWrapper::new` and `init`: allocation and conversion helpers returning `DLArc<dyn DeliverToRead>`.
- `DeliverToRead for NodeWrapper`: clears wrapper-specific delivery state and delegates actual BR emission to `Node::do_work_locked`.

## Control Flow
`Process::get_node` may retry node acquisition with a freshly allocated `CritIncrWrapper` if `Node::incr_refcount_allow_zero2one` returns `CouldNotDeliverCriticalIncrement`. Once initialized with a node, the wrapper is pushed to a thread queue. When delivered, `NodeWrapper::do_work` takes the owner process lock, asserts that the wrapper and strong zero-to-one state are set, clears those bits, and then calls the node's shared delivery logic.

## Dependencies
- Depends directly on `node::Node` and its `do_work_locked` helper.
- Uses the generic delivery/list infrastructure from `rust_binder_main.rs`.
- Participates in the `DeliveryState` protocol defined in `node.rs`.

## Integration Points
- Only used from the strong zero-to-one fallback path in `Node::incr_refcount_allow_zero2one_with_wrapper`.
- Queued as a normal Binder read-side work item, so it shares process/thread work queues with transactions, codes, and notifications.

## Risks
- This file is small but correctness-critical. If it fails to clear `has_pushed_wrapper` and `has_strong_zero2one`, the node can become permanently wedged in a queued state.
- The wrapper depends on `Node::do_work_locked` semantics staying compatible with being called from both direct-node and wrapper contexts.

## Test/Build Signals
- Build signal is compile-time coupling to `Node::do_work_locked` and `CritIncrWrapper` re-export in `node.rs`.
- A useful runtime regression case is a strong zero-to-one increment racing with an already queued node work item; userspace should still receive the correct `BR_ACQUIRE` on the initiating thread.
