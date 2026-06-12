# Research: sources/linux/include/linux/rbtree.h

## Purpose
This header exposes Linux's intrusive red-black tree API, including linking, insertion, deletion, lookup helpers, cached-leftmost variants, linked-node variants, RCU linking, and iteration helpers.

## Important APIs/data structures
It consumes `struct rb_node`, `rb_node_linked`, `rb_root`, `rb_root_cached`, and `rb_root_linked` from `rbtree_types.h`. Macros include `rb_parent`, `rb_entry`, empty/clear checks, postorder iteration, and `rb_for_each`. Core APIs are `rb_insert_color`, `rb_erase`, `rb_erase_linked`, `rb_next`, `rb_prev`, postorder traversal, replace, and RCU replace. Inline helpers implement `rb_first`, `rb_last`, `rb_link_node`, `rb_link_node_rcu`, cached insert/erase/replace, `rb_add*`, `rb_find_add*`, `rb_find*`, and duplicate-key iteration.

## Control flow
Users embed an `rb_node` in their own object, perform a custom tree descent using a comparison or less function, link the node, then rebalance via insert helpers. Lookup descends left/right using caller-provided comparison. Deletion erases and rebalances, with cached roots updating leftmost pointers.

## Dependencies
It includes `container_of`, rbtree types, standard definitions, and RCU update helpers. It intentionally avoids generic callback-heavy APIs for performance, but newer helpers accept comparison callbacks.

## Integration points
Many kernel subsystems use this as a low-level ordered map/set primitive. RCU helpers integrate with lockless readers where callers can tolerate documented limitations and manage lifetime.

## Risks
Callers own ordering, locking, and object lifetime. `rb_find_rcu()` can return false negatives during concurrent rotations. Linked-node helpers maintain prev/next only when used consistently with linked roots.

## Test/build signals
Signals include rbtree selftests, insertion/deletion ordering, cached-leftmost correctness, duplicate-key iteration, RCU lookup stress, and subsystem tests that mutate ordered indices under their expected locks.
