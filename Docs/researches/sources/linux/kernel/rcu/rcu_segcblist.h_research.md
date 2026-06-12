# Research: sources/linux/kernel/rcu/rcu_segcblist.h

## Purpose

`rcu_segcblist.h` is the internal RCU header declaring segmented callback list operations and defining small inline predicates/accounting helpers.

## Important APIs and Data Structures

- Simple callback helpers: `rcu_cblist_n_cbs()`, `rcu_cblist_init()`, enqueue/flush/dequeue declarations.
- Segmented list predicates: `rcu_segcblist_empty()`, `rcu_segcblist_n_cbs()`, `rcu_segcblist_is_enabled()`, `rcu_segcblist_is_offloaded()`, `rcu_segcblist_restempty()`, and `rcu_segcblist_segempty()`.
- Flag helpers: `rcu_segcblist_set_flags()`, `rcu_segcblist_clear_flags()`, and `rcu_segcblist_test_flags()`.
- Full API declarations cover initialization, disabling, readiness checks, first-callback access, enqueue/entrain, extract/insert, advance, accelerate, and merge.

## Control Flow

Inline helpers read list lengths and flags with `READ_ONCE()` or atomics depending on `CONFIG_RCU_NOCB_CPU`. Segment emptiness is derived from tail pointer relationships: the done segment is empty when its tail points at `head`, and later segments are empty when adjacent tail pointers match. The header leaves mutation-heavy operations to the `.c` file.

## Dependencies

The header includes `linux/rcu_segcblist.h`, which provides the public structures, segment constants, and flags. It also relies on `CONFIG_RCU_NOCB_CPU`, atomics, `READ_ONCE()`/`WRITE_ONCE()`, and `IS_ENABLED()`.

## Integration Points

RCU implementation files include this header to manage per-CPU or offloaded callback queues. The predicate helpers are used to decide whether callbacks are ready, pending, offloaded, or safe to disable.

## Risks

`rcu_segcblist_empty()` only checks the head pointer and can be false-negative/false-positive for callback accounting while callbacks are temporarily extracted for invocation; callers needing barrier correctness should use `rcu_segcblist_n_cbs()`. Tail-pointer predicates depend on list invariants established by the implementation file. Offload detection is only meaningful when NOCB support is compiled in.

## Test and Build Signals

Build signals include successful compilation with and without `CONFIG_RCU_NOCB_CPU`. Runtime signals include correct enabled/offloaded flag transitions, segment-empty predicates matching list operations, and total count reads remaining reliable for barrier decisions.
