# Research: sources/linux/tools/perf/util/thread.h

## Purpose
Defines struct thread and inline accessors for identity, maps, comm state, namespaces, filtering, ELF machine metadata, private state, and LBR stitching.

## Important APIs/Data Structures
- Primary symbols visible in this file: addr_location, map, perf_record_namespaces, thread_stack, unwind_libunwind_ops, lbr_stitch, list_head, perf_sample, callchain_cursor_node, maps, rw_semaphore, nsinfo, srccode_state, machine, namespaces, comm, thread, symbol.
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
Users allocate/get/put thread objects, mutate state via accessors, and call lookup helpers for maps/symbols and thread memory.

## Dependencies
- Direct includes observed in the file: <linux/refcount.h>, <linux/list.h>, <stdio.h>, <unistd.h>, <sys/types.h>, "srccode.h", "symbol_conf.h", <strlist.h>, <intlist.h>, "rwsem.h", "callchain.h", <internal/rc_check.h>.
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
Included across machine, symbol, unwind, callchain, session, and top/report code as the primary thread abstraction.

## Risks
Many fields are guarded by reference checking or locks in the implementation; bypassing accessors or assuming comm/map ownership can break concurrency and lifetime expectations.

## Test/Build Signals
- Build with thread-safety annotations and run tests that create, fork, filter, resolve, and release threads under ordered event processing.
- Review build matrix coverage because this file contains preprocessor-gated paths.
