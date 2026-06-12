# Research: sources/linux/arch/powerpc/platforms/cell/spufs/file.c

## Purpose
- Defines the contents and semantics of per-context files under `spufs`.
- Bridges userspace VFS operations to SPU local store, problem-state mappings, mailbox/signaling channels, DMA command submission, statistics, debug views, and coredump readers.

## Important APIs/Data Structures
- `struct spufs_attr` and `DEFINE_SPUFS_SIMPLE_ATTRIBUTE` / `DEFINE_SPUFS_ATTRIBUTE`: helpers for scalar read/write pseudo-files with optional context acquisition behavior.
- Large set of `file_operations` and `vm_operations_struct` instances for `mem`, `regs`, `fpcr`, `mbox`, `ibox`, `wbox`, `signal1`, `signal2`, `cntl`, `mfc`, `mss`, `psmap`, `switch_log`, and info/debug files.
- Exported callbacks used elsewhere: `spufs_ibox_callback()`, `spufs_wbox_callback()`, `spufs_mfc_callback()`, `spu_ibox_read()`, `spu_wbox_write()`, and `spu_switch_log_notify()`.
- Directory descriptors: `spufs_dir_contents[]`, `spufs_dir_nosched_contents[]`, `spufs_dir_debug_contents[]`, and `spufs_coredump_read[]`.

## Control Flow
- Open handlers typically store `ctx` in `file->private_data`, increment per-inode opener counts, and register address spaces in `ctx` so `context.c` can unmap them during save/restore.
- Read/write operations acquire the context either live (`spu_acquire`) or saved (`spu_acquire_saved`) depending on whether hardware state or stable CSA state is required.
- Mmap fault handlers split into two models: `mem` maps local store directly, while `spufs_ps_fault()` waits for runnable hardware state and maps live problem-state PFNs only when the context is loaded.
- Mailbox and DMA files use waitqueues plus `spufs_wait()` to sleep until callbacks or status changes make progress possible.
- `spufs_mfc_write()` validates user DMA commands, waits for runnable state, submits them through `ctx->ops`, and tracks outstanding tag bits in `ctx->tagwait`.
- Stats/debug files derive human-readable state from `ctx->stats`, optional switch-log buffers, and current backend operations.

## Dependencies
- Depends on nearly every other file in this subset: `context.c` for acquisition helpers, `sched.c` for stats and switch logging, `hw_ops.c`/`backing_ops.c` through `ctx->ops`, `spufs.h` for shared constants/types, and `sputrace.h` for fault mmap tracing.
- Uses PowerPC-specific SPU structures from `<asm/spu.h>` and `<asm/spu_info.h>`.
- Uses generic VFS, mmap, coredump, poll, seq_file, and uaccess infrastructure.

## Integration Points
- `inode.c` consumes the exported directory descriptor arrays to populate new context directories.
- `coredump.c` serializes files listed in `spufs_coredump_read[]`.
- `spu_base.c` IRQ handlers invoke the callback functions installed by `sched.c`, which wake the waitqueues defined and consumed here.
- `run.c` and user syscalls drive execution, but most user-visible state manipulation happens through these file operations.

## Risks
- This file centralizes many synchronization models: saved-state locking, live-state locking, mapping lifetimes, waitqueues, and interrupt callbacks. Small mistakes can create stale mappings or sleeping-with-lock bugs.
- Some comments note intentional compromises, such as poll paths that still sleep under `state_mutex`.
- `spufs_mfc_open()` restricts DMA files to the owning `mm` and exclusive inode use; bypassing those assumptions would be dangerous.
- The file list differs for `SPU_CREATE_NOSCHED`, so tooling must not assume all files always exist.

## Test/Build Signals
- Built into `spufs.o`.
- Successful mount and context creation should expose the directory entries named in `spufs_dir_contents[]` or `spufs_dir_nosched_contents[]`.
- Runtime counters in `stat`, `switch_log`, mailbox info files, and `.ctx` debug nodes provide strong behavioral signals without needing extra instrumentation.
