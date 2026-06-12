# Research: sources/linux/tools/perf/util/thread.c

## Purpose
Implements perf's thread object lifecycle, comm and namespace history, map ownership, fork inheritance, architecture detection, memory reads, and LBR stitch cleanup.

## Important APIs/Data Structures
- Primary symbols visible in this file: thread, comm, namespaces, perf_record_namespaces, thread__prepare_access_maps_cb_args, maps, thread__e_machine_callback_args, machine, dso, perf_session, addr_location, lbr_stitch, stitch_list, thread__init_maps(), thread__maps(), void(), thread__set_priv_destructor(), thread__delete().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
thread__new initializes locks/lists/default comm, map setup shares or creates maps, event handlers update comm/namespace state, fork clones metadata, and put/delete tears down maps, stacks, namespaces, comms, nsinfo, and private data.

## Dependencies
- Direct includes observed in the file: <elf.h>, <errno.h>, <fcntl.h>, <stdlib.h>, <stdio.h>, <string.h>, <linux/kernel.h>, <linux/zalloc.h>, "dso.h", "session.h", "thread.h", "thread-stack.h", "debug.h", "namespaces.h", "comm.h", "map.h".
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
Central to machine thread tables, maps, comm, namespaces, unwind, dso/symbol resolution, procfs reads, and callchain code.

## Risks
Reference counting, shared map groups, rwsem-protected lists, live /proc fallback, and unwind access invalidation are easy sources of lifetime or stale-symbol bugs.

## Test/Build Signals
- Run perf record/report/script over fork/exec workloads, namespace changes, multithreaded processes, DWARF callchains, and live targets with maps disabled.
