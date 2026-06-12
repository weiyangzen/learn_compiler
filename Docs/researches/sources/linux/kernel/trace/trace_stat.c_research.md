# Research: sources/linux/kernel/trace/trace_stat.c

## Purpose
`trace_stat.c` provides generic tracefs infrastructure for one-shot statistic or histogram outputs. A tracer registers callbacks, and this file creates a `trace_stat/<name>` file that snapshots, sorts, displays, and releases the tracer's stat entries on each open.

## Important APIs/Data Structures
- `struct stat_node` wraps a tracer-provided stat pointer in an rbtree node.
- `struct stat_session` stores one registered stat file, its `tracer_stat`, rbtree root, mutex, dentry, and list linkage.
- `all_stat_sessions` tracks registered sessions under `all_stat_sessions_mutex`.
- `stat_dir` is the root `trace_stat` directory.
- Public APIs are `register_stat_tracer()` and `unregister_stat_tracer()`.

## Control Flow
Registration validates required callbacks, rejects duplicate tracer pointers, allocates a session, initializes the tracefs file, and links the session globally. On file open, `stat_seq_init()` clears stale nodes, calls the tracer's `stat_start()` and repeated `stat_next()` callbacks, inserts each returned stat into a descending rbtree using `stat_cmp()` or `dummy_cmp()`, and attaches the session to the seq_file.

Seq iteration optionally emits headers first, then walks the rbtree with `rb_first()` and `rb_next()`, calling the tracer's `stat_show()` for each entry. Release clears the rbtree and calls optional `stat_release()` per stat entry. Unregistration removes the tracefs file, clears outstanding session state, destroys the mutex, and frees the session.

## Dependencies
The file depends on `trace_stat.h`, tracefs, tracing initialization, seq_file, security lockdown for tracefs, lists, mutexes, rbtree helpers, and tracer-provided iterator/show/release callbacks.

## Integration Points
Any tracer that can produce a one-shot set of stat records fills a `struct tracer_stat` and calls `register_stat_tracer()`. Users then read the generated file under `trace_stat` to get sorted output.

## Risks
- Stats are copied into an rbtree on every open, so large stat sets can allocate memory and block open.
- `stat_seq_init()` assigns `dummy_cmp` into the caller's `tracer_stat` when no comparator is supplied, mutating the registration object.
- The implementation assumes tracer iterators remain valid during snapshot collection and that `stat_release()` can free or drop each captured pointer safely.
- `destroy_session()` calls `__reset_stat_session()` without taking `stat_mutex`; unregistration must not race active opens.

## Test/Build Signals
Runtime signals include `trace_stat` directory creation and readable stat files from registered tracers. Build failures usually reflect changes to tracefs, seq_file, rbtree, security lockdown, or `struct tracer_stat`.
