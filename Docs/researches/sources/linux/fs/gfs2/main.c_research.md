# Research: sources/linux/fs/gfs2/main.c

## Purpose
`main.c` is the GFS2 module entry/exit file. It initializes global caches, workqueues, mempools, debugfs/sysfs support, quota hash/LRU/shrinker infrastructure, glock infrastructure, and registers the `gfs2` and `gfs2meta` filesystem types.

## Important APIs/Data Structures
- `gfs2_control_wq`: global workqueue used by clustered DLM recovery control.
- `gfs2_init_inode_once`: slab constructor for `struct gfs2_inode`, initializing embedded inode state, locks, ordered list, quota allocation pointer, holders, reservation tree node, and iopen holder.
- `gfs2_init_glock_once`: slab constructor for `struct gfs2_glock`, initializing holder/LRU/AIL lists and counters.
- `gfs2_init_gl_aspace_once`: initializes a glock plus its metadata address space.
- `init_gfs2_fs`: module init path.
- `exit_gfs2_fs`: module teardown path.

## Control Flow
Module init initializes qstr constants, quota hash buckets, sysfs, quota LRU, glock subsystem, several kmem caches, the quota-data shrinker, recovery/control/freeze workqueues, the page mempool, debugfs, and both filesystem registrations. Each failure label tears down only resources that were already initialized.

Module exit reverses global setup: quota shrinker and glock subsystem exit, debugfs unregisters, filesystem types unregister, workqueues and LRU are destroyed, `rcu_barrier` waits for deferred quota-data frees, mempools/caches are destroyed, and sysfs is uninitialized.

## Dependencies
The file uses Linux module, slab, RCU, list LRU, atomic, mempool, buffer-head, and workqueue infrastructure. It depends on GFS2 superblock, sysfs, glock, quota, recovery, directory, and glops headers for global symbols and constructors.

## Integration Points
- `ops_fstype.c` consumes `gfs2_fs_type`/`gfs2meta_fs_type`, whose registration happens here.
- `lock_dlm.c` queues recovery-control work on `gfs2_control_wq`.
- `recovery.c` queues journal recovery work on `gfs2_recovery_wq`.
- `log.c`/`lops.c` allocate log I/O pages from `gfs2_page_pool`.
- `quota.c` uses quota caches, `gfs2_qd_lru`, and shrinker initialization from this lifecycle.

## Risks
- Init failure unwinding must remain exactly ordered; destroying uninitialized caches/workqueues or leaking earlier resources would break module load/unload.
- `rcu_barrier` is required before cache destruction because quota data objects are freed via RCU callbacks.
- Slab constructors establish invariants for many subsystems; missing list/head initialization can later corrupt glock, inode, or AIL state.

## Test/Build Signals
- Module load should print `GFS2 installed` after both filesystem registrations succeed.
- Module unload should complete without cache-in-use warnings, RCU callback use-after-free, or workqueue leaks.
- Build signals include availability of global symbols referenced across the GFS2 object set.
