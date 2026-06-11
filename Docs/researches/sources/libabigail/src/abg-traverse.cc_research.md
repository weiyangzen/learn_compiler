# Research: sources/libabigail/src/abg-traverse.cc

Source group: `group-004740-73757cab160a`
Grouped report: `Docs/researches/groups/group-004740-73757cab160a_research.md`

## `sources/libabigail/src/abg-traverse.cc`
Purpose: implements the minimal state for `ir::traversable_base`, specifically whether a node is currently being visited during traversal.

Important symbols/configuration: `traversable_base::priv` with `bool visiting_`, constructor/destructor, `visiting() const`, and `visiting(bool)` setter.

Dependencies: only depends on `abg-traverse.h` and the internal pimpl pattern conventions from `abg-internal.h`.

Integration role: this is shared traversal bookkeeping for IR nodes. Traversal code can mark nodes as “in progress” to prevent recursion issues or detect cycles while walking the ABI IR graph.

Risks: no synchronization; the flag is plainly mutable state, so concurrent traversal over the same node graph would need external coordination. Semantics are intentionally narrow: `false` means both “not yet visited” and “already finished visiting”.

Study notes: this file is tiny but important conceptually. The actual traversal algorithms are elsewhere; this file just provides the per-node reentrancy marker.
