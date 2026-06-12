# Research: sources/linux/fs/gfs2/file.c

## Purpose

`file.c` implements GFS2 file and directory `file_operations`, plus file attribute handling, mmap fault handling, buffered/direct I/O wrappers, fallocate support, fsync behavior, ioctl support, and clustered POSIX/flock locking when DLM locking is enabled.

The file is primarily VFS glue, but almost every operation is wrapped in glock acquisition to keep inode size, metadata, page cache, allocation, and cluster lock state coherent.

## Important APIs/Data Structures

- Operation tables:
  - `gfs2_file_fops` and `gfs2_dir_fops` for DLM-backed locking builds.
  - `gfs2_file_fops_nolock` and `gfs2_dir_fops_nolock` for local flock behavior.
- Seek/read/write:
  - `gfs2_llseek()` handles `SEEK_END`, `SEEK_DATA`, `SEEK_HOLE`, `SEEK_CUR`, and `SEEK_SET`.
  - `gfs2_file_read_iter()` wraps generic buffered reads and direct reads with glock and page-fault retry logic.
  - `gfs2_file_write_iter()` handles append-size refresh, write checks, direct write fallback to buffered write, timestamp updates, and sync.
  - `gfs2_file_direct_read()`, `gfs2_file_direct_write()`, and `gfs2_file_buffered_write()` implement the actual glock-aware I/O paths.
- Attributes and flags:
  - `fsflag_gfs2flag[]` maps VFS file flags to GFS2 dinode flags.
  - `gfs2_fileattr_get()`, `gfs2_fileattr_set()`, `do_gfs2_set_flags()`, and `gfs2_set_inode_flags()` expose and persist file attributes.
- mmap and page faults:
  - `gfs2_mmap()`, `gfs2_fault()`, and `gfs2_page_mkwrite()` enforce glock protection and allocate backing blocks for shared writable faults.
- Allocation:
  - `gfs2_fallocate()`, `__gfs2_fallocate()`, `fallocate_chunk()`, and `calc_max_reserv()` reserve blocks, quota, resource groups, and transactions for preallocation or punch hole.
- Open/close/fsync:
  - `gfs2_open_common()`, `gfs2_open()`, `gfs2_release()`, and `gfs2_fsync()`.
- ioctls:
  - `gfs2_ioctl()` supports `FITRIM` and `FS_IOC_GETFSLABEL`; compat support forwards compatible commands.
- Cluster file locking under `CONFIG_GFS2_FS_LOCKING_DLM`:
  - `gfs2_lock()` uses DLM POSIX lock APIs.
  - `gfs2_flock()`, `do_flock()`, `do_unflock()`, and `__flock_holder_uninit()` implement flock locks via `gfs2_flock_glops`.

Key data structures used here include `struct gfs2_inode`, `struct gfs2_sbd`, `struct gfs2_holder`, `struct gfs2_file`, and `struct gfs2_alloc_parms` from `incore.h`.

## Control Flow

Read flow:

1. Direct I/O reads acquire the inode glock in deferred mode and call `iomap_dio_rw()` with page faults disabled or marked nofault.
2. Buffered reads first try generic read without I/O under pagefault-disabled conditions, then acquire a shared glock and retry when I/O or user faults are needed.
3. On user page faults, the code drops the glock, faults in a bounded user window, and retries.

Write flow:

1. `gfs2_file_write_iter()` records a size hint and refreshes inode size for append.
2. It takes `inode_lock()`, runs generic write checks, and removes file privileges.
3. Direct writes try deferred-glock direct I/O and fall back to buffered write for remaining data or beyond-EOF cases.
4. Buffered writes acquire the inode glock exclusively, optionally lock the statfs inode for rindex writes, call `iomap_file_buffered_write()`, and use the same fault-in/retry scheme.
5. Successful buffered writes are synced when required by the iocb flags.

`gfs2_page_mkwrite()` is a separate write path for mmap: it takes an exclusive inode glock, validates EOF, updates time, calculates allocation/quota/resource reservations, starts a transaction, unstuffs inline files if needed, allocates backing blocks, marks the folio dirty, and waits for stable writeback.

Fallocate flow takes the inode lock and exclusive glock, validates mode/size, obtains write access, then either punches holes or allocates in quota/resource-group-bounded chunks with transactions.

## Dependencies

Within this subset, `file.c` depends on:

- `gfs2.h` for `CREATE`-style constants.
- `incore.h` for GFS2 core structures and flags.
- `glock.h` for holder/glock acquisition APIs and lock state constants.
- `glops.h` for `gfs2_ail_flush()` and `gfs2_flock_glops`.
- `inode.h` for inode predicates, `gfs2_open_common()` declaration, seek helpers, file attribute declarations, and `gfs2_set_aops()`.

It also uses Linux VFS, iomap, fileattr, DLM lock, folio, writeback, and ioctl APIs, plus other GFS2 allocation/log/quota helpers declared outside the listed files.

## Integration Points

- `inode.c` installs these file operation tables in `gfs2_set_iop()` and uses `gfs2_open_common()` for atomic open completion.
- `glock.c` provides all glock holder operations used around VFS actions.
- `glops.c` sync/invalidation behavior makes fsync, mmap, and writeback safe across demotions.
- `incore.h` defines `struct gfs2_file`, which is allocated per open and stores flock state.
- `inode.h` exposes `gfs2_fileattr_get()`, `gfs2_fileattr_set()`, and `gfs2_set_inode_flags()` for inode operation tables.

## Risks

- Page-fault avoidance is subtle. Holding a glock while triggering user or page-cache faults can deadlock, so the nofault/drop/fault-in/retry paths are safety-critical.
- Direct-write fallback to buffered write must preserve O_DIRECT semantics by syncing and invalidating buffered pages for the fallback range.
- Changing `GFS2_DIF_JDATA` flushes data, waits, truncates pages, and updates ordered inode state. Missing any step can mix journaling modes unsafely.
- `gfs2_page_mkwrite()` combines glock, quota, resource group, transaction, folio, and EOF races; incorrect cleanup order can leak reservations or leave locked folios.
- Flock handling stores a glock holder inside `file->private_data`; close, unlock, and file spinlock ordering prevent sleeping under `file->f_lock`.
- Fallocate rejects most modes and jdata files except rindex; broadening support would require transaction and journaling review.

## Test/Build Signals

- Build success verifies operation-table signatures against VFS and optional compat/DLM conditionals.
- Functional signals include reads/writes, append writes, O_DIRECT fallback, mmap shared writes, fsync, fallocate/punch-hole, FITRIM, get-label ioctl, directory iteration, file attributes, and open/release quota accounting.
- Cluster-specific tests should cover POSIX locks, flock locks, remote invalidation, and concurrent direct I/O.
- Error-path signals include no leaked glock holders, no locked folios on fault failure, no leaked quota/resource reservations, and clean unmount after active file workloads.
