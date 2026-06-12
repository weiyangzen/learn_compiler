# Research: sources/linux/drivers/android/binder_internal.h

## Purpose
This header is the core internal contract for the C Binder driver. It defines the major binder-wide structures for contexts, devices, binderfs mounts, work queues, nodes, references, processes, threads, transactions, and object unions, along with helper declarations for binderfs and device registration.

## Important APIs/Data Structures
- Binder device/filesystem state: `binder_context`, `binder_device`, `binderfs_mount_opts`, `binderfs_info`, `binder_debugfs_entry`.
- Global stats/work items: `binder_stats`, `binder_work`, `binder_error`, `enum binder_stat_types`.
- Object graph state: `binder_node`, `binder_ref_death`, `binder_ref_freeze`, `binder_ref_data`, `binder_ref`.
- Execution state: `binder_proc`, `binder_thread`, `binder_txn_fd_fixup`, `binder_transaction`.
- Object transport union: `struct binder_object` wrapping all binder UAPI object layouts.
- Declarations: `binder_fops`, binderfs helpers, `init_binderfs`, `binder_add_device`, `binder_remove_device`, and the optional KUnit `binder_vm_fault()` declaration.

## Control Flow
The header primarily documents lock ownership and lifetime flow rather than executing code. It establishes Binder’s three main internal work domains: per-process (`binder_proc.todo`), per-thread (`binder_thread.todo`), and per-node async work (`binder_node.async_todo`). It also codifies lock ordering (`outer` -> `node` -> `inner`), process/thread dead/frozen state tracking, and transaction linkage through `from_parent`, `to_parent`, and per-thread `transaction_stack`.

## Dependencies
- Linux fs, list, miscdevice, mutex, refcount, uid/gid, and type headers.
- Binder allocator definitions from `binder_alloc.h`.
- Dynamic descriptor bitmap support from `dbitmap.h`.
- Binderfs UAPI declarations from `<uapi/linux/android/binderfs.h>`.

## Integration Points
- Shared by Binder core C files, binderfs, allocator tests, and tracing.
- `binder_proc.alloc` embeds the allocator defined in `binder_alloc.h`.
- `binder_proc.dmap` uses the dynamic bitmap helper from `dbitmap.h` for descriptor allocation.
- `binder_transaction` and `binder_buffer` field names are consumed by tracepoints in `binder_trace.h` and by other Binder subsystems.

## Risks
- This is the most coupling-heavy Binder header in the listed set; structure layout and documented locking assumptions are foundational, so mismatches can create race conditions or subtle lifetime bugs throughout the driver.
- It mixes older C Binder model types with newer binderfs and dbitmap additions, which increases cross-subsystem surface area.
- Any change to lock-order or dead/frozen semantics here must be validated against all queueing and teardown paths.

## Test/Build Signals
- The header exposes KUnit-only `binder_vm_fault()` for test builds.
- Rich comments on lock protection and invariants act as build-time maintenance signals for reviewers even though they are not executable tests.
