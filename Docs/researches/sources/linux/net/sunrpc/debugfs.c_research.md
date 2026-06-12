# Research: sources/linux/net/sunrpc/debugfs.c

## Purpose
This file implements SunRPC debugfs observability for RPC clients and transports, and registers SunRPC fault-injection controls when fault injection is enabled. It creates `/sys/kernel/debug/sunrpc` subtrees for client tasks, transport info, and optional `fail_sunrpc` controls.

## Important APIs/Data Structures
- Global dentries `topdir`, `rpc_clnt_dir`, and `rpc_xprt_dir` represent the debugfs hierarchy.
- Client APIs are `rpc_clnt_debugfs_register()` and `rpc_clnt_debugfs_unregister()`.
- Transport APIs are `rpc_xprt_debugfs_register()` and `rpc_xprt_debugfs_unregister()`.
- Module lifecycle APIs are `sunrpc_debugfs_init()` and `sunrpc_debugfs_exit()`.
- Under `CONFIG_FAIL_SUNRPC`, exported `fail_sunrpc` is a `struct fail_sunrpc_attr` with disconnect/cache-wait ignore toggles.

## Control Flow
- Initialization creates `sunrpc`, `rpc_clnt`, and `rpc_xprt` directories, then initializes fault injection controls if configured.
- Client registration creates a directory named by the client ID, a `tasks` seq-file, and symlinks to each associated transport debugfs directory.
- The `tasks` seq-file locks the client's task list during iteration, prints each active task, and releases the client reference on file close.
- Transport registration creates a unique transport directory and an `info` file that prints netid, address, port, state, netns inode number, and optional source address.
- Exit removes the entire SunRPC debugfs subtree recursively and clears global dentry pointers.

## Dependencies
- Uses debugfs, seq_file, SunRPC scheduler/client/transport APIs, and per-net types.
- Fault injection controls depend on `fail.h` and `CONFIG_FAIL_SUNRPC`.
- Client transport symlink creation depends on `rpc_clnt_iterate_for_each_xprt()` from `clnt.c`.

## Integration Points
- `rpc_client_register()` and client free paths in `clnt.c` call client debugfs register/unregister.
- Transport creation/destruction paths call xprt debugfs register/unregister.
- `cache.c` and transport code can consult `fail_sunrpc` settings to alter fault injection behavior.

## Risks
- `tasks_stop()` prints the header after task rows rather than before them, which is intentional in this seq-file flow but can surprise parsers.
- Symlink names are limited to `xprt` and `xprtN`; clients with many transports rely on short generated names.
- Debugfs creation failures are mostly nonfatal and may leave partial observability.
- The `tasks` iterator holds `cl_lock` across seq iteration callbacks, so show logic must remain lightweight.
- Fault-injection attributes alter runtime behavior and must be isolated to debug/test builds.

## Test/Build Signals
- Build coverage should include configurations with and without `CONFIG_FAIL_SUNRPC`.
- Runtime checks should verify debugfs directory creation, client task listing during active RPC calls, transport info output, symlinks for multiple transports, and cleanup on client/transport destruction.
- Fault injection tests should confirm the three ignore toggles appear and influence configured failure paths.
