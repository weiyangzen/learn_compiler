# Research: sources/linux/tools/perf/util/thread_map.c

## Purpose
Builds perf_thread_map instances from PIDs, TIDs, comma-separated strings, procfs task directories, or synthesized thread-map events.

## Important APIs/Data Structures
- Primary symbols visible in this file: perf_thread_map, dirent, str_node, strlist, perf_record_thread_map, filter(), thread_map__new_by_pid(), thread_map__new_by_tid(), perf_thread_map__new_dummy(), thread_map__new_by_pid_str(), thread_map__new_all_cpus(), thread_map__new_by_tid_str(), thread_map__fprintf(), get_comm(), comm_init(), thread_map__read_comms(), thread_map__copy_event(), thread_map__has().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
It scans /proc/<pid>/task when needed, parses numeric lists and ranges, initializes comm strings from procfs, copies maps from events, and removes entries by compacting arrays.

## Dependencies
- Direct includes observed in the file: <dirent.h>, <errno.h>, <limits.h>, <stdbool.h>, <stdlib.h>, <stdio.h>, <sys/types.h>, <sys/stat.h>, <unistd.h>, "string2.h", "strlist.h", <string.h>, <api/fs/fs.h>, <linux/string.h>, <linux/zalloc.h>, "asm/bug.h".
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
Feeds evlist/evsel opening code, target selection, stat/top/report displays, and synthetic event replay.

## Risks
Parsing errors, procfs races, all-threads expansion, comm allocation failures, and thread removal can leave partially populated maps or misleading err_thread values.

## Test/Build Signals
- Test PID, TID, all-thread, invalid-list, disappearing-task, and synthesized thread-map inputs; verify comm names and removal behavior.
