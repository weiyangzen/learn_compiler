# Research: sources/linux/include/linux/rcu_segcblist.h

## Purpose
This header defines RCU callback-list structures, including simple callback lists and segmented callback lists used to track grace-period readiness and callback offloading state.

## Important APIs/data structures
`struct rcu_cblist` stores a head, tail pointer, and length, with `RCU_CBLIST_INITIALIZER`. Segments are indexed by `RCU_DONE_TAIL`, `RCU_WAIT_TAIL`, `RCU_NEXT_READY_TAIL`, and `RCU_NEXT_TAIL`, with `RCU_CBLIST_NSEGS` equal to four. `SEGCBLIST_ENABLED` and `SEGCBLIST_OFFLOADED` flag segmented list state. `struct rcu_segcblist` stores the shared head, per-segment tails, per-segment grace-period sequence numbers, length, segment lengths, and flags. `RCU_SEGCBLIST_INITIALIZER` sets all tails to the head.

## Control flow
Callbacks enter the next segment, become associated with future grace-period sequence numbers, move toward ready segments as grace periods advance, and eventually enter the done segment for invocation. With `CONFIG_RCU_NOCB_CPU`, length is atomic to support callback offloading.

## Dependencies
It includes types and atomic definitions and depends on `struct rcu_head`. `CONFIG_RCU_NOCB_CPU` changes the length field type.

## Integration points
Tree RCU and SRCU internals use these structures to manage callback queues and no-CB CPU offloading state machines. The header is exposed because SRCU structure sizing depends on it.

## Risks
Segment-tail invariants are subtle; empty and non-empty segment rules must be preserved or callbacks can be invoked too early or delayed indefinitely. Offload state transitions require careful locking outside this header.

## Test/build signals
Signals include RCU callback torture tests, callback flooding, grace-period advancement, no-CB CPU offload/deoffload tests, atomic length accounting, and SRCU builds that include the structure definitions.
