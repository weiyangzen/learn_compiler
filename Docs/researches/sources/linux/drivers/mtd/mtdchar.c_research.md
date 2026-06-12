# Research: sources/linux/drivers/mtd/mtdchar.c

## Purpose
This file implements the MTD character device interface on major `MTD_CHAR_MAJOR`. It is the main user-space control surface for raw MTD read/write, erase, OOB access, OTP modes, bad-block operations, lock/unlock, ECC layout queries, and runtime partition changes.

## Important APIs/Data Structures
`struct mtd_file_info` stores the opened `mtd_info` and current file mode (`normal`, `raw`, `OTP factory`, or `OTP user`). `mtd_fops` provides llseek, read, write, ioctl, compat ioctl, open, release, and NOMMU mmap hooks. Helpers include `mtdchar_writeoob()`, `mtdchar_readoob()`, `mtdchar_write_ioctl()`, `mtdchar_read_ioctl()`, `otp_select_filemode()`, `shrink_ecclayout()`, and `mtdchar_blkpg_ioctl()`.

## Control Flow
`mtdchar_open()` decodes the minor number, rejects write access through the read-only minor or non-writeable MTDs, obtains the MTD with `get_mtd_device()`, and stores file-private state. Read/write calls allocate a bounded kernel buffer with `mtd_kmalloc_up_to()` and dispatch to normal, raw OOB-backed, or OTP operations based on file mode. `mtdchar_ioctl()` first classifies commands as safe or requiring write access, then handles information queries, erase, OOB read/write, modern MEMREAD/MEMWRITE requests, lock/unlock, bad-block, OTP, ECC, file-mode, and `BLKPG` partition commands. The unlocked and compat ioctl paths serialize on the master `chrdev_lock`.

## Dependencies
The file depends on MTD core APIs, partition helpers from `mtdcore.h`, user-copy helpers, compat ioctl support, and optional NOMMU mapping support. It is initialized and cleaned up by `mtdcore.c` through `init_mtdchar()` and `cleanup_mtdchar()`.

## Integration Points
Device nodes are created by `mtdcore.c` as `mtdN` and `mtdNro`. The char device can mutate partitions through `mtd_add_partition()` and `mtd_del_partition()`, query OOB layout from the core, and operate on partition or master devices using master-offset translations handled by `mtdcore.c`.

## Risks
The ioctl surface is broad and directly exposes destructive operations; permission checks rely on file mode and `CAP_SYS_ADMIN` for `BLKPG`. Legacy OOB/ECC ioctls have truncation and compatibility behavior that must remain stable. Large user transfers are chunked and can return partial progress, so callers must handle short reads/writes and ECC status carefully.

## Test/Build Signals
`mtdchar` is built into the core MTD object and registered during `init_mtd()`. Tests should cover read-only minor write rejection, raw and normal reads, OOB ioctl limits, MEMREAD/MEMWRITE stats, OTP mode switching, bad-block ioctls, `BLKPG` permission checks, and compat ioctl translation.
