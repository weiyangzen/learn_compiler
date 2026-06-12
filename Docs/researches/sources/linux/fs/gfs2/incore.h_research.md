# Research: sources/linux/fs/gfs2/incore.h

## Purpose

`incore.h` defines the in-memory structures that tie GFS2's VFS, glock, allocation, journaling, quota, and superblock state together. It is the central type header for the files in this subset. The implementation files use these structures to coordinate clustered locking, inode state, resource groups, transactions, log state, quota accounting, and mount-wide control state.

## Important APIs/Data Structures

- Log and transaction structures:
  - `struct gfs2_log_header_host` stores host-endian log header state.
  - `struct gfs2_log_operations` defines journal element callbacks.
  - `struct gfs2_trans` tracks transaction reservations, buffer lists, revoke counts, and AIL linkage.
  - `struct gfs2_bufdata` attaches journal metadata to buffer heads and glocks.
- Allocation/resource-group structures:
  - `struct gfs2_bitmap` holds resource group bitmap buffer and clone state.
  - `struct gfs2_rgrpd` represents a resource group, including its glock, free/reserved counters, bitmap array, reservation tree, and flags.
  - `struct gfs2_blkreserv` and `struct gfs2_alloc_parms` model multi-block reservations and allocation targets.
- Locking structures:
  - `struct lm_lockname` is the rhashtable key for glocks: lock number, filesystem pointer, and lock type.
  - `struct gfs2_glock_operations` is the per-type callback table used by `glock.c`.
  - `struct gfs2_lkstats` and `struct gfs2_pcpu_lkstats` store lock timing/count statistics.
  - `struct gfs2_holder` is a queued lock request with owner pid, requested state, flags, error, and wait/holder bits.
  - `struct gfs2_glock` is the central lock object: state/target/demote state, holder list, callback table, DLM lock status block, attached object pointer, LRU node, AIL counters, delayed work, and iopen delete work state.
- Inode/file structures:
  - `struct gfs2_inode` embeds `struct inode` and adds disk inode identity, inode and iopen glocks, quota data, reservation state, disk flags, tree height, directory depth, and hash cache state.
  - `GFS2_I()` and `GFS2_SB()` convert generic VFS objects to GFS2-specific state.
  - `struct gfs2_file` stores per-open flock mutex and flock glock holder.
- Quota and journal structures:
  - `struct gfs2_qadata` and `struct gfs2_quota_data` track quota locks, references, buffered quota records, and quota LVB state.
  - `struct gfs2_jdesc` stores journal inode, extents, recovery state, replay counters, and revoke replay list.
- Superblock/mount structures:
  - `struct gfs2_args` stores mount options such as lock protocol, quota mode, data mode, localflocks, and error policy.
  - `struct gfs2_tune` stores runtime tuning parameters.
  - `struct lm_lockstruct` stores lock-manager mount state, DLM lockspace, recovery flags, and recovery arrays.
  - `struct gfs2_sbd` is the mount-wide state object: VFS superblock, computed constants, glock workqueues, inode pointers, statfs state, resource groups, journal state, log state, quota state, freeze state, debugfs state, and lock-manager state.

Important inline helpers include `glock_type()`, `glock_number()`, `gfs2_aspace()`, `gfs2_glstats_inc()`, `gfs2_sbstats_inc()`, and `gfs2_max_stuffed_size()`.

## Control Flow

This header does not run code beyond small inline helpers. It establishes the state that implementation files mutate:

1. Mount state is held in `struct gfs2_sbd`.
2. VFS inodes embed `struct gfs2_inode`, which points to inode and iopen glocks.
3. Glocks hold queues of `struct gfs2_holder` requests and use `struct gfs2_glock_operations` callbacks to run type-specific actions.
4. File operations in `file.c` and inode operations in `inode.c` acquire glocks, update inode/resource/quota state, and begin transactions using the structures defined here.
5. `glops.c` consumes `gl_object` pointers to interpret glocks as inodes or resource groups and sync/invalidate their associated state.

## Dependencies

`incore.h` includes core Linux headers for VFS inodes, kobjects, workqueues, DLM, buffer heads, RCU, completions, rbtrees, percpu data, lockref, rhashtable, and mutexes. It also depends on on-disk GFS2 structures through types referenced from included Linux GFS2 headers in consumers.

Within this subset, it is included by `glock.h`, `glops.h`, `file.c`, `glock.c`, `glops.c`, and `inode.c`.

## Integration Points

- `glock.c` owns `struct gfs2_glock` lifecycle, holder queueing, hash/LRU management, DLM completion handling, and debug iteration.
- `glops.c` implements `struct gfs2_glock_operations` callbacks that interpret `gl_object` as `struct gfs2_inode` or `struct gfs2_rgrpd`.
- `inode.c` fills and mutates `struct gfs2_inode`, sets operation tables, creates/deletes dinodes, and uses `GFS2_I()`/`GFS2_SB()` throughout.
- `file.c` uses `struct gfs2_file`, `struct gfs2_holder`, `struct gfs2_alloc_parms`, inode flags, resource reservations, and superblock data-mode/tuning fields.
- `glock.h` provides public APIs over the raw structures declared here.

## Risks

- `struct gfs2_glock` state fields are protected by `gl_lockref.lock`; consumers must respect that split between locked and unlocked fields.
- `gl_object` is a raw `void *` that depends on the glock type. Incorrect object attachment or clearing would make `glops.c` interpret the pointer incorrectly.
- Many fields are coupled to journaling and DLM ordering. Updating inode/resource-group/quota/log counters without the right glock and transaction context can corrupt on-disk state.
- The bit positions in `GLF_*`, `GIF_*`, `HIF_*`, `SDF_*`, and related enums are shared contracts across files. Reuse or reordering can alter behavior silently.
- `GFS2_I()` assumes `struct inode` is embedded in `struct gfs2_inode`; that layout is explicit in the struct and must not change casually.

## Test/Build Signals

- Build success across this subset is the first signal because most files depend on these type layouts.
- Runtime signals include successful mount/unmount, glock debugfs dumps, inode lookup/create/delete, fsync, fallocate, rename, quota updates, resource-group allocation, and DLM recovery.
- Lock statistics and glock debug output can expose inconsistent state, stuck holders, unexpected demotion flags, or reference leaks.
