# Research: sources/linux/include/linux/list_bl.h

## Purpose
Defines bit-locked hlist buckets where the low bit of the head pointer stores a lock. This supports scalable hash tables with a compact per-bucket lock and no extra lock field.

## Important APIs/Data Structures
`struct hlist_bl_head` stores the first node pointer plus the lock bit. `struct hlist_bl_node` stores `next` and `pprev`. APIs include `INIT_HLIST_BL_HEAD`, `INIT_HLIST_BL_NODE`, `hlist_bl_first`, `hlist_bl_set_first`, `hlist_bl_empty`, `hlist_bl_add_head`, `hlist_bl_add_before`, `hlist_bl_add_behind`, `hlist_bl_del`, `hlist_bl_del_init`, `hlist_bl_lock`, `hlist_bl_unlock`, and iteration macros.

## Control Flow
Callers lock the bucket with `hlist_bl_lock`, mutate the hlist while preserving the low-bit lock marker in head updates, and release with `hlist_bl_unlock`. Add/delete helpers mask off `LIST_BL_LOCKMASK` when converting the head pointer to a node pointer.

## Dependencies
Includes `linux/list.h` for list conventions and poison values, and `linux/bit_spinlock.h` for bit lock operations. `LIST_BL_LOCKMASK` is enabled on SMP or debug spinlock builds.

## Integration Points
Used by hash tables that need per-bucket locking without increasing head size. The API mirrors hlist enough for object containers to use familiar `container_of` patterns.

## Risks
Node alignment must leave the low pointer bit free. Updates to `h->first` must preserve the lock bit; helpers do this, but ad hoc manipulation would break locking. The mutation contract assumes the low bit is set during modification.

## Test/Build Signals
`CONFIG_DEBUG_LIST` turns internal consistency checks into `BUG_ON`. Concurrency bugs surface as stuck bit locks, corrupted bucket chains, or impossible low-bit pointer values.
