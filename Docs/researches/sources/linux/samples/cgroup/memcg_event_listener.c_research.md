# Research: sources/linux/samples/cgroup/memcg_event_listener.c

## Purpose
- cgroup v2 memory event listener that watches `/sys/fs/cgroup/<cgroup>/memory.events`, parses counters, and prints deltas when inotify reports modifications.

## Important APIs/Data Structures
- `struct memcg_counters` stores low, high, max, oom, oom_kill, and oom_group_kill counters.
- `struct memcg_events` stores current counters, path, inotify fd, and watch descriptor.
- `get_memcg_counter()` validates and parses one named counter line.
- `read_memcg_events()` reads the file and optionally prints deltas.
- `process_memcg_events()`, `monitor_events()`, `initialize_memcg_events()`, and `cleanup_memcg_events()` manage inotify lifecycle.

## Control Flow
- `main()` requires a cgroup name, initializes state from its `memory.events`, then enters an infinite poll loop.
- Initialization reads baseline counters and registers an `IN_MODIFY` watch on the events file.
- When inotify reports modification, the program rereads all counters, compares them with stored values, prints positive deltas, and updates the baseline.

## Dependencies
- Depends on cgroup v2 memory controller files under `/sys/fs/cgroup`, inotify, poll, and standard libc parsing.
- Requires permission to read the target `memory.events` file.

## Integration Points
- Built by `samples/cgroup/Makefile` as a modern memcg event sample.
- Complements the legacy eventfd listener by using cgroup v2 file notification and counter diffs.

## Risks
- Counter parsing assumes the kernel file order/names match the hard-coded map.
- Inotify can coalesce modifications, so printed deltas are aggregate changes rather than one line per kernel event.
- `monitor_events()` is infinite, so cleanup after the loop is effectively unreachable in normal operation.

## Test/Build Signals
- Startup prints initialized counter values and the monitored path.
- Runtime signal is `Received event` followed by per-counter delta messages.
- Failures exit with `err()`/`warnx()` diagnostics for file, parse, inotify, or poll errors.
