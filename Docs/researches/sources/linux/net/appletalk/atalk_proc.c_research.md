# Research: sources/linux/net/appletalk/atalk_proc.c

## Purpose
`atalk_proc.c` provides procfs inspection files for the AppleTalk stack under `/proc/net/atalk`.

## Important APIs and Data Structures
The file defines seq_file operations for interfaces, routes, sockets, and AARP entries. It reads global AppleTalk structures from `ddp.c`: `atalk_interfaces`, `atalk_routes`, `atrtr_default`, and `atalk_sockets`, using their corresponding locks.

The entry points are `atalk_proc_init()` and `atalk_proc_exit()`.

## Control Flow
`atalk_proc_init()` creates the `atalk` proc directory and then creates `interface`, `route`, `socket`, and `arp` seq files. Any failure removes the whole subtree. `atalk_proc_exit()` removes the subtree on module exit.

Each seq iterator takes the matching read lock at `start`, walks the list or hlist through `next`, prints a header for `SEQ_START_TOKEN`, and releases the lock in `stop`.

## Dependencies
The file depends on `CONFIG_PROC_FS`, procfs helpers, seq_file, init-net proc namespace, AppleTalk data structures, socket UID formatting, and `aarp_seq_ops` from `aarp.c`.

## Integration Points
`ddp.c` calls `atalk_proc_init()` during AppleTalk module initialization and `atalk_proc_exit()` during cleanup. The AARP proc iterator is integrated through `proc_create_seq_private()` with `struct aarp_iter_state` private storage.

## Risks
Proc iteration holds read locks while formatting output, so it must avoid sleeping operations. The route output prints the default route inside the per-entry show path, which can duplicate default information across route entries. The files are init-net-only.

## Test and Build Signals
Build signals require `CONFIG_ATALK` with `CONFIG_PROC_FS`. Runtime signals are creation and removal of `/proc/net/atalk/interface`, `route`, `socket`, and `arp`, plus stable reads while interfaces, routes, sockets, and AARP entries change.
