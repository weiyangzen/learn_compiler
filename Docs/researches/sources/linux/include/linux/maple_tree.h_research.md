# Research: sources/linux/include/linux/maple_tree.h

## Purpose
Declares the generic Maple Tree indexed range data structure. It provides lock-aware, RCU-capable storage of pointers by unsigned long index/range and the state-machine API used by memory-management code for VMAs and other range maps.

## Important APIs/Data Structures
- Slot and metadata constants describe node layouts for 32-bit and 64-bit builds.
- `struct maple_tree` is the public tree root with flags, lock state, and root pointer.
- `struct maple_node`, `struct maple_range_64`, `struct maple_arange_64`, and metadata structs describe internal node storage.
- `struct ma_state` and `struct ma_wr_state` carry traversal/write cursor state, bounds, allocation request data, and status.
- Public tree APIs include `mtree_load()`, `mtree_insert()`, `mtree_insert_range()`, allocation search helpers, `mtree_store[_range]()`, `mtree_erase()`, `mtree_dup()`, and `mtree_destroy()`.
- Advanced cursor APIs include `mas_walk()`, `mas_store()`, `mas_erase()`, `mas_find*()`, `mas_prev*()`, `mas_next*()`, `mas_empty_area*()`, `mas_preallocate()`, `mas_nomem()`, and `mas_destroy()`.
- Init and iteration helpers include `MTREE_INIT`, `DEFINE_MTREE`, `MA_STATE`, `mt_for_each`, and `mas_for_each`.

## Control Flow
Callers initialize a tree with flags, take the appropriate lock or use configured external locking, then load/store/erase entries or drive a `ma_state` cursor across ranges. Write paths can preallocate nodes before taking critical locks, recover from allocation failure with `mas_nomem()`, and later destroy unused allocations. RCU-enabled trees defer safe freeing to the Maple Tree implementation.

## Dependencies
Includes kernel bug, RCU, spinlock, types, lockdep, GFP, and optional test support. It depends heavily on Linux pointer tagging, bit operations, and synchronization primitives.

## Integration Points
This is a shared infrastructure header for mm/VMA management and any subsystem needing compact range-indexed pointer storage. Debug hooks integrate with `CONFIG_DEBUG_MAPLE_TREE`, and RCU flags integrate with lockless readers.

## Risks
Entries in the reserved low range and tagged node bits have strict invariants. Locking must match `MT_FLAGS_LOCK_*` and external-lock configuration. Cursor status handling is subtle: stale `ma_state` bounds or ignored error states can corrupt range operations. Node-slot constants differ by word size, so code must avoid hard-coded assumptions.

## Test/Build Signals
Build signals include mm and Maple Tree users compiling on 32-bit and 64-bit configs. Runtime signals include Maple Tree self-tests/debug validation, VMA map operations, RCU traversal under mutation, allocation-failure recovery, range iteration correctness, and `mt_validate()` checks under debug builds.
