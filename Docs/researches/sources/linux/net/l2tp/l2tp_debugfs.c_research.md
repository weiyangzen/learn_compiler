# Research: sources/linux/net/l2tp/l2tp_debugfs.c

## Purpose

`l2tp_debugfs.c` exposes L2TP tunnel and session state through debugfs. It creates `/sys/kernel/debug/l2tp/tunnels`, renders per-namespace tunnel/session information with seq_file, and lets pseudowire modules append session-specific details through the `session->show` callback.

## Important APIs and Data Structures

- `rootdir` stores the debugfs `l2tp` directory dentry.
- `struct l2tp_dfs_seq_data` tracks the network namespace, namespace tracker, tunnel/session iterator keys, and current referenced tunnel/session.
- Iterator helpers `l2tp_dfs_next_tunnel()` and `l2tp_dfs_next_session()` wrap core lookup iteration and release previous references.
- `l2tp_dfs_seq_tunnel_show()` renders tunnel IDs, peer IDs, socket addresses, ports, version, encapsulation, session count, refcounts, and stats.
- `l2tp_dfs_seq_session_show()` renders session IDs, pseudowire type, sequence state, refcount, config, cookies, stats, and optional pseudowire-specific data.
- `l2tp_dfs_fops` wires debugfs file operations to seq_file open/read/seek/release.

## Control Flow

Module init creates the debugfs directory and a `tunnels` file. On open, the file allocates iterator private data and derives the target network namespace from the current process PID. The seq_file start routine emits a header for position zero. Subsequent reads advance through tunnels and sessions by calling core lookup APIs that take references. Tunnel entries are printed before their sessions; when a tunnel has no next session, iteration moves to the next tunnel.

The stop and release paths drop any held session/tunnel references and the tracked network namespace. Module exit removes the debugfs directory recursively.

## Dependencies

The file depends on debugfs, seq_file, network namespaces, namespace tracking, core L2TP lookup/reference APIs, socket address fields from IPv4/IPv6 sockets, and atomic stats. It conditionally prints IPv6 socket addresses when IPv6 is enabled.

## Integration Points

This module is selected by `CONFIG_L2TP_DEBUGFS` and linked as `l2tp_debugfs.o`. It integrates with `l2tp_core.c` through `l2tp_tunnel_get_next()`, `l2tp_session_get_next()`, `l2tp_tunnel_put()`, `l2tp_session_put()`, and common tunnel/session fields. Pseudowires such as `l2tp_eth.c` can install `session->show` to append implementation-specific lines.

## Risks

Debugfs output walks mutable tunnel/session state, so reference handling around iteration is critical. The seq iterator advances one object at a time and returns `NULL` from `next()`, relying on `start()` to move based on file position; changes must preserve that pattern. Namespace selection by current PID means the observed namespace is opener-dependent. Cookie printing assumes configured cookie lengths and indexes only when length is non-zero; future cookie length changes would need careful formatting updates.

## Test and Build Signals

Build signals include compilation only when `DEBUG_FS` and `L2TP` are enabled. Runtime signals include creation/removal of the `l2tp/tunnels` debugfs file, readable output in namespaces with zero or multiple tunnels/sessions, correct refcount release after short reads and seeks, pseudowire-specific output for ethernet sessions, and no lockdep/refcount warnings during concurrent tunnel deletion while reading debugfs.
