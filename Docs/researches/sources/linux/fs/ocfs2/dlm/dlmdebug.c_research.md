# Research: sources/linux/fs/ocfs2/dlm/dlmdebug.c

## Purpose
`dlmdebug.c` provides diagnostic printing and debugfs views for OCFS2 DLM state. It formats lock resources, locks, master-list entries, domain maps, recovery state, purge lists, and lock queues for troubleshooting.

## Important APIs/Data Structures
- `dlm_print_one_lock_resource()` and `__dlm_print_one_lock_resource()` dump a `struct dlm_lock_resource`; the double-underscore variant expects `res->spinlock` held.
- `dlm_print_one_lock()` is exported and dumps the lock resource attached to a `struct dlm_lock`.
- `dlm_errname()` maps `enum dlm_status` values to symbolic names and is exported.
- `dlm_print_one_mle()` formats a `struct dlm_master_list_entry`.
- With `CONFIG_DEBUG_FS`, debugfs files are created for `dlm_state`, `locking_state`, `mle_state`, and `purge_list`.
- `struct debug_lockres` tracks seq-file iteration state for lock-resource dumps.

## Control Flow
Plain printk helpers lock the relevant resource or lock, stringify lock names and nodemaps, and traverse `granted`, `converting`, and `blocked` queues. MLE dumping reports type, master/new-master nodes, heartbeat event attachment, in-use flag, refcount, and maybe/vote/response/node maps.

Under `CONFIG_DEBUG_FS`, each domain gets a debugfs subdirectory. `debug_state_open()`, `debug_mle_open()`, and `debug_purgelist_open()` allocate a page, render a snapshot into it, set the inode size, and serve it through `simple_read_from_buffer()`. `locking_state` uses seq-file helpers to walk `dlm->tracking_list`, get a lock-resource reference, dump it into a page buffer, and release references on close.

## Dependencies
- DLM structures and lock queues from `dlmcommon.h`.
- Domain helpers from `dlmdomain.h`.
- Linux debugfs, seq-file, kref, list, spinlock, and bitmap helpers.
- Cluster constants such as `O2NM_MAX_NODES` and OCFS2 lockname conventions for diagnostic stringification.

## Integration Points
- `dlmdomain.c` calls `dlm_create_debugfs_root()` at module init, `dlm_destroy_debugfs_root()` at exit, `dlm_create_debugfs_subroot()` during context allocation, and `dlm_debug_init()` after domain join setup.
- Error paths in convert, lock, and master code call print helpers to dump inconsistent resources or MLEs.
- `dlm_errname()` is available to other DLM/OCFS2 code as an exported status formatter.

## Risks
- Debug rendering walks live lists under spinlocks. Added formatting must avoid sleeping allocations or long operations while holding spinlocks.
- `dlm_print_one_mle()` allocates a page and calls `dump_mle()` but does not print the buffer in this file; consumers expecting console output may not get it from that helper alone.
- `stringify_lockname()` embeds OCFS2-specific lockname knowledge in the DLM debug layer; changes to lockname formats can make debug output misleading.
- Debugfs page buffers truncate large domains; counters are more reliable than complete listings when output nears `PAGE_SIZE`.

## Test/Build Signals
- Build signals depend on `CONFIG_DEBUG_FS`: the non-debugfs build should compile only inline stubs from `dlmdebug.h`, while debugfs builds compile file operations and seq operations.
- Runtime signals: mounting debugfs and reading `o2dlm/<domain>/dlm_state`, `locking_state`, `mle_state`, and `purge_list` should not leak refs or crash while locks migrate or recover.
- Diagnostic output should be checked during denied conversion, bad deref, migration, and recovery paths because those call the print helpers under stress.
