# Research: sources/linux/net/sunrpc/sysctl.c

## Purpose
`sysctl.c` provides the `/proc/sys/sunrpc` sysctl interface for SunRPC debugging. When SunRPC debug support is enabled, it exposes mutable debug masks for RPC, NFS, NFSD, and NLM, plus a read-only transport listing.

## Important APIs/data structures
- Global exported debug masks: `rpc_debug`, `nfs_debug`, `nfsd_debug`, and `nlm_debug`.
- `proc_dodebug()` parses and formats debug mask values in hexadecimal-style sysctl files.
- `proc_do_xprt()` returns the service transport list produced by `svc_print_xprts()`.
- `debug_table[]` defines the sysctl entries under the `sunrpc` table.
- `sunrpc_table_header` tracks registration state for idempotent register/unregister.
- `rpc_register_sysctl()` and `rpc_unregister_sysctl()` install and remove the table when `CONFIG_SUNRPC_DEBUG` is enabled.

## Control flow
- Module initialization elsewhere calls `rpc_register_sysctl()`, which registers `debug_table` under `sunrpc` if it is not already registered.
- Reading a debug mask calls `proc_dodebug()` with `write == false`; it prints the current mask as `0x%04x` and appends a newline if space permits.
- Writing a debug mask trims leading whitespace, copies the user payload into a small temporary buffer, parses it with `simple_strtol()`, validates trailing characters, and stores the result in the table's `data` pointer.
- Writing `rpc_debug` additionally calls `rpc_show_tasks(&init_net)` to dump current RPC tasks.
- Reading `transports` calls `svc_print_xprts()` into a fixed local buffer and then uses `memory_read_from_buffer()` to copy data to the user buffer.
- Cleanup calls `rpc_unregister_sysctl()`, unregistering the table and clearing the header pointer.

## Dependencies
- Linux sysctl infrastructure: `struct ctl_table`, `register_sysctl()`, and `unregister_sysctl_table()`.
- SunRPC debug and service transport helpers: `rpc_show_tasks()` and `svc_print_xprts()`.
- User-buffer helpers including `memory_read_from_buffer()`.
- Conditional compilation through `CONFIG_SUNRPC_DEBUG`.

## Integration points
- Other SunRPC, NFS, NFSD, and lock-manager code reads the exported debug masks to control diagnostic output.
- The `transports` sysctl surfaces service transport state from the server transport subsystem.
- The register/unregister functions are part of SunRPC module lifecycle wiring.

## Risks
- The sysctl handlers exist only when `CONFIG_SUNRPC_DEBUG` is enabled; callers must not assume the registration functions exist in non-debug builds unless guarded by the same configuration.
- `proc_dodebug()` uses a 20-byte temporary buffer and rejects longer writes; user-facing tooling must send compact numeric values.
- `proc_do_xprt()` uses a 256-byte local buffer, so transport output can be truncated by `svc_print_xprts()` if too many transports are active.
- Debug mask writes are not synchronized beyond natural aligned integer stores; this is acceptable for debug flags but not for stronger semantics.

## Test/build signals
- Build signals are `CONFIG_SUNRPC_DEBUG=y/m` coverage and non-debug configuration coverage.
- Runtime checks include reading and writing each debug sysctl, verifying invalid trailing input returns `-EINVAL`, and confirming `rpc_debug` writes trigger task display.
- The `transports` file should show active service transports and should return stable partial reads through `*ppos`.
