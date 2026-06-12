# Research: sources/linux/net/unix/garbage.c

## Purpose
This file implements garbage collection for AF_UNIX SCM_RIGHTS cycles. Passing Unix sockets over Unix sockets can create reference cycles that ordinary file reference counting cannot break; this collector tracks an inflight graph of socket-file transfers, detects dead strongly connected components, and purges skbs that hold only cyclic references.

## Important APIs/data structures
- `struct unix_vertex` represents an inflight AF_UNIX socket with outgoing edges, DFS/SCC indices, out degree, and list membership.
- `struct unix_edge` connects a predecessor socket whose file was sent to a successor receiver socket.
- `unix_gc_lock` protects the inflight graph, vertex lists, graph state, and user inflight counters.
- Public lifecycle functions include `unix_prepare_fpl()`, `unix_add_edges()`, `unix_del_edges()`, `unix_update_edges()`, `unix_destroy_fpl()`, `unix_peek_fpl()`, and `unix_schedule_gc()`.
- `unix_graph_state`, `unix_graph_cyclic_sccs`, `unix_unvisited_vertices`, and `unix_visited_vertices` cache graph cyclicity and traversal state.

## Control flow
- When an skb is prepared to carry SCM_RIGHTS, `unix_prepare_fpl()` allocates vertices/edges and schedules GC if needed.
- When that skb is queued to a receiver, `unix_add_edges()` creates graph edges from each inflight Unix socket file to the receiver and increments the sender user's `unix_inflight` count.
- When the skb is consumed or destroyed, `unix_del_edges()` removes those edges and decrements stats/counters.
- The workqueue handler `unix_gc()` marks GC in progress, skips if the graph is known non-cyclic, otherwise runs full Tarjan-style SCC walking (`unix_walk_scc()`) or a faster cached cyclic-SCC pass, collects dead SCC queues into a hitlist, marks contained file lists dead, and purges the skbs.
- `unix_schedule_gc()` avoids frequent GC for small inflight counts but queues or flushes work when graph state and per-user pressure justify it.

## Dependencies
- Depends on file/socket introspection (`unix_get_socket()`), skb queues, SCM file-list structures, AF_UNIX socket internals, workqueues, and TCP state constants for listener handling.
- Integrated with `af_unix.c` through SCM attach/detach/stat hooks and listener embryo updates.

## Integration points
- `af_unix.c` calls this file when sending, receiving, peeking, orphaning, or destroying skbs with passed file descriptors.
- Listener/embryo sockets are handled by redirecting successor vertices through `listener` where appropriate.
- `unix_peek_fpl()` invalidates final refcount checks during GC if `MSG_PEEK` duplicates file references concurrently.

## Risks
- Incorrect edge accounting can either leak cyclic socket/file references or collect reachable sockets.
- The SCC algorithm is iterative but subtle: vertex index markers, grouped/unvisited swaps, and cached cyclic SCC counts must remain coherent across graph mutations.
- `MSG_PEEK` can temporarily duplicate file references; missing the seqcount invalidation would make final refcount checks unsound.
- GC purges receive queues, including listener embryo queues, so locking order with receive queue locks is safety-critical.

## Test/build signals
- SCM_RIGHTS tests should create self-referential and multi-socket cycles, close all external fds, and verify eventual collection.
- Tests should cover non-cyclic transfers, listener/accepted embryo sockets, `MSG_PEEK` races, high `unix_inflight` pressure, and namespace/socket close interactions.
- Lockdep/KASAN/KCSAN builds are valuable because graph mutation and queue purging are concurrency-heavy.
