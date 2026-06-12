# Research: sources/linux/fs/afs/main.c

## Purpose
`main.c` is the module and network-namespace lifecycle entry point for kAFS. It registers module parameters, allocates global workqueues, initializes per-net AFS state, registers the filesystem, creates the `/proc/fs/afs` symlink, and tears everything down on exit.

## Important APIs/Data Structures
- Module parameters: `debug` controls AFS debug output and `rootcell` seeds the workstation cell.
- `afs_wq` is the general AFS workqueue; `afs_async_calls` and `afs_lock_manager` are allocated here but declared/used elsewhere.
- `afs_init_sysname` selects an architecture-specific default `@sys` substitution string.
- `afs_net_ops` registers `afs_net_init()` and `afs_net_exit()` as per-network-namespace hooks.

## Control Flow
`afs_init()` allocates the three workqueues, registers `afs_net_ops`, registers the filesystem through `afs_fs_init()`, and creates a proc symlink from `fs/afs` to `../self/net/afs`. `afs_net_init()` fills `struct afs_net`: UUID, work items, locks, cell trees, probe state, sysname defaults, procfs, root cell, and RxRPC socket. Error paths unwind in reverse order. `afs_net_exit()` marks the namespace dead, purges probes/cells/servers, closes RxRPC, cleans procfs and sysnames, destroys IDR state, and frees address preferences.

## Dependencies
The file depends on module/init infrastructure, procfs, workqueues, net namespace generic storage, random UUID generation, and internal AFS setup functions from proc, cell, rxrpc, server, probe, and superblock code.

## Integration Points
`super.c` provides `afs_fs_init()`/`afs_fs_exit()` and the `afs_net_id` generic-net identifier. `rxrpc.c` provides `afs_open_socket()`, `afs_close_socket()`, and async call processing. `proc.c` installs per-net proc entries. `cell.c` initializes and purges cells. Fileserver probing and server waiting are coordinated through functions declared in `internal.h`.

## Risks
Initialization order is critical: the RxRPC socket is opened only after proc/cell setup and after net core readiness via `late_initcall()`. Error unwinding must leave no outstanding work or RCU callbacks. Namespace teardown relies on `net->live = false` before purging so asynchronous workers stop creating new persistent state.

## Test/Build Signals
Build requires the module lifecycle and net namespace hooks to compile with the rest of AFS. Runtime signals include the registration printk messages, proc symlink creation, successful filesystem registration, and clean teardown without outstanding call/server/inode warnings. Mounting AFS in multiple network namespaces exercises `afs_net_init()`/`afs_net_exit()`.
