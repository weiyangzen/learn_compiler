# Research: sources/linux/net/x25/x25_proc.c

## Purpose

`x25_proc.c` provides procfs monitoring for X.25 routes, sockets, and forwarding entries under `/proc/net/x25` when procfs is enabled.

## Important APIs/Data Structures

- `x25_seq_route_ops` lists route prefixes, significant digits, and devices.
- `x25_seq_socket_ops` lists active sockets, LCIs, state, sequence numbers, timers, queues, and inode.
- `x25_seq_forward_ops` lists forwarding LCI/device pairs.
- `x25_proc_init()` creates the proc directory and files.
- `x25_proc_exit()` removes the subtree.

## Control Flow

Each seq_file start callback acquires the matching read lock and returns list or hlist positions. Show callbacks print a header for the list head/start token and then one formatted line per object. Init creates `x25/route`, `x25/socket`, and `x25/forward`; failure removes the whole subtree. When `CONFIG_PROC_FS` is disabled, init/exit are no-ops.

## Dependencies

The file depends on procfs, seq_file, init_net proc directories, X.25 global route/socket/forward lists and locks, socket memory accounting, and `x25_display_timer()`.

## Integration Points

`af_x25.c` calls proc init during module load and proc exit during unload. Operators and tests can inspect runtime protocol state through these files.

## Risks

The proc output is diagnostic text with implicit format expectations. It reads live protocol structures under list locks, but device names and socket fields still reflect asynchronous protocol state. Proc creation is all-or-nothing for the subtree.

## Test/Build Signals

Build depends on `CONFIG_PROC_FS`. Runtime checks include successful creation/removal of `/proc/net/x25`, correct headers, route/socket/forward entries appearing after ioctls and connections, and empty no-op behavior without procfs.
