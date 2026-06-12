# Research: sources/linux/include/linux/rbtree_latch.h

## Purpose
This header defines latched red-black trees, a two-copy rbtree structure that permits lockless lookups in contexts where readers cannot be forced out, such as NMI-sensitive paths.

## Important APIs/data structures
`struct latch_tree_node` embeds two `rb_node` instances. `struct latch_tree_root` contains a `seqcount_latch_t` and two `rb_root` copies. `struct latch_tree_ops` supplies `less` for insertion and `comp` for lookup. Helpers implement per-copy insertion, erase, and find, plus public `latch_tree_insert()`, `latch_tree_erase()`, and `latch_tree_find()`.

## Control flow
Writers serialize externally, begin a latch write sequence, update tree copy 0, flip the latch, update tree copy 1, and end the sequence. Readers sample the latch sequence, search the indicated stable copy under RCU read-side protection, and retry if the sequence changed.

## Dependencies
It includes rbtree, seqlock, and RCU headers. Correct operation relies on latch sequence semantics and RCU-safe pointer reads during tree descent.

## Integration points
Subsystems needing ordered lookup from NMI or other unconditional contexts can use this instead of seqlock plus single rbtree. It builds directly on normal rbtree operations and seqcount latch primitives.

## Risks
The header explicitly states that iterations may still observe modifications; it supports lookup, not stable traversal. Writers must be serialized, and erased nodes must survive an RCU grace period before reuse or free.

## Test/build signals
Signals include concurrent writer/reader stress, lockless lookup from RCU read sections, erase followed by grace-period-delayed free, and validation that lookup either finds a fully linked node or safely returns NULL during updates.
