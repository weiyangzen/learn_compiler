# Research: sources/linux/arch/powerpc/platforms/book3s/vas-api.c

## Purpose
`sources/linux/arch/powerpc/platforms/book3s/vas-api.c` implements the Book3S VAS userspace API for accelerator windows, currently the NX-GZIP path. It provides the character-device, ioctl, mmap, and fault-handling layer that lets a userspace process open a transmit window, map a paste address, issue coprocessor work, and recover from translation or migration-related failures.

## Important APIs/Data Structures
Key entry points are `get_vas_user_win_ref`, `ref_get_pid_and_task`, `vas_update_csb`, `vas_dump_crb`, `coproc_open`, `coproc_ioc_tx_win_open`, `coproc_release`, `do_fail_paste`, `vas_mmap_fault`, `vas_mmap_close`, .... Important local data structures include `coproc_dev`, `cdev`, `device`, `class`, `vas_user_win_ops`, `coproc_instance`, `vas_window`, `vas_user_win_ref`, .... Prominent macros/constants are `pr_fmt`. Direct header coupling is visible through includes such as `linux/kernel.h`, `linux/device.h`, `linux/cdev.h`, `linux/fs.h`, `linux/slab.h`, `linux/uaccess.h`, `linux/kthread.h`, `linux/sched/signal.h`, ....

## Control Flow
A userspace client opens the device, issues `VAS_TX_WIN_OPEN` through `ioctl`, then `mmap`s the paste page and submits requests through the mapped interface. The kernel path in this file opens and stores a `coproc_instance`, allocates or tears down the underlying `vas_window`, handles paste faults in `vas_mmap_fault()`, and updates CSB state or signals the process when address translation fails.

## Dependencies
Compile-time dependencies include `linux/kernel.h`, `linux/device.h`, `linux/cdev.h`, `linux/fs.h`, `linux/slab.h`, `linux/uaccess.h`, `linux/kthread.h`, `linux/sched/signal.h`, `linux/mmu_context.h`, `linux/io.h`, ....

## Integration Points
The file integrates upward with userspace via `/dev/crypto/<name>`, `ioctl`, and `mmap`, and downward with architecture-specific VAS backends through `vas_user_win_ops` callbacks such as `open_win`, `close_win`, and `paste_addr`.

## Risks
This file crosses userspace/kernel and MMU boundaries, so the main risks are lifetime bugs around `pid`/`mm` references, stale `mmap` state during migration or credit loss, and fault paths that either mis-signal the process or leave accelerator state inconsistent. The paste-fault emulation path is especially sensitive because it rewrites userspace architectural state after a page fault.

## Test/Build Signals
There are no dedicated selftests in the file itself, so practical verification comes from successful compilation, symbol registration, and board boot logs showing the expected machine, IRQ, or device initialization path.
