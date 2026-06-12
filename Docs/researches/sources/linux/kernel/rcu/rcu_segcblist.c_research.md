# Research: sources/linux/kernel/rcu/rcu_segcblist.c

## Purpose

`rcu_segcblist.c` implements simple and segmented RCU callback list operations used to track callbacks by grace-period readiness while preserving ordering and `rcu_barrier()` correctness.

## Important APIs and Data Structures

- Simple list APIs: `rcu_cblist_init()`, `rcu_cblist_enqueue()`, `rcu_cblist_flush_enqueue()`, and `rcu_cblist_dequeue()`.
- Segmented list APIs: `rcu_segcblist_init()`, `rcu_segcblist_disable()`, `rcu_segcblist_enqueue()`, `rcu_segcblist_entrain()`, extract/insert helpers, `rcu_segcblist_advance()`, `rcu_segcblist_accelerate()`, and `rcu_segcblist_merge()`.
- Accounting helpers maintain total length and per-segment lengths, using atomic length when `CONFIG_RCU_NOCB_CPU` is enabled.
- Segments are `RCU_DONE_TAIL`, `RCU_WAIT_TAIL`, `RCU_NEXT_READY_TAIL`, and `RCU_NEXT_TAIL`.

## Control Flow

Simple callback lists append and dequeue `rcu_head` chains with a head pointer, tail pointer, and length. Segmented lists initialize all segment tails to the head and start enabled. Normal enqueue increments ordered total/per-segment counts, appends to `RCU_NEXT_TAIL`, and updates tail pointers.

`rcu_segcblist_advance()` moves callbacks whose grace-period sequence has completed into the done segment and compacts remaining pending segments. `rcu_segcblist_accelerate()` merges newer pending callbacks into an earlier segment when better GP information shows they can complete sooner. Extraction functions split done or pending callbacks into simple lists for invocation, migration, or reinsertion. Merge is CPU-hotplug-oriented: it extracts source done/pending callbacks, transfers counts and lists to the destination, clears source length, and reinitializes the source.

## Dependencies

This file depends on RCU callback structures, segment constants from public/internal RCU headers, CPU hotplug lock assertions, interrupt/kernel helpers, `READ_ONCE()`/`WRITE_ONCE()`, atomics, memory barriers, and `ULONG_CMP_LT()` sequence comparisons.

## Integration Points

Tree RCU, tree SRCU, Tasks RCU, NOCB callback offload, CPU hotplug migration, and `rcu_barrier()`-style primitives use these lists to organize callbacks. `rcu_segcblist_entrain()` is specifically for barrier-like callbacks that must wait behind prior callbacks rather than for a new grace period.

## Risks

Length updates are deliberately fully ordered around 0-to-1 and 1-to-0 transitions so `rcu_barrier()` never misses callbacks; weakening barriers can allow module unload while callbacks still reference module text. Segment tail pointer manipulation is subtle and can lose callbacks if reordered incorrectly. Merging pending callbacks makes them start over for GP purposes, which is intentional but affects latency.

## Test and Build Signals

Build requires `CONFIG_RCU_NEED_SEGCBLIST`. Runtime/test signals include matching total and per-segment callback counts, callbacks advancing only after appropriate GP sequence completion, no missed callbacks under `rcu_barrier()`, correct CPU-hotplug merge behavior, and NOCB builds using atomic length accounting.
