# Research: sources/linux/tools/perf/util/threads.c

## Purpose
Maintains the machine's TID-indexed thread table with lookup, creation, deletion, and iteration helpers.

## Important APIs/Data Structures
- Primary symbols visible in this file: threads_table_entry, thread, hashmap_entry, key_hash(), key_equal(), threads__init(), threads__exit(), threads__nr(), __threads_table_entry__set_last_match(), threads_table_entry__set_last_match(), threads__remove_all_threads(), threads__remove(), threads__for_each_thread().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
A hashmap stores table entries keyed by TID, each with a cached last-match thread; findnew creates thread objects and inserts them, while remove paths detach and drop references.

## Dependencies
- Direct includes observed in the file: "threads.h", "machine.h", "thread.h".
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
Used by machine/session event processing to resolve fork, exit, comm, mmap, and sample events to struct thread objects.

## Risks
Locking and reference ownership are critical because table entries cache thread pointers and iteration must tolerate removals.

## Test/Build Signals
- Run event streams with repeated TID lookup, fork/exit churn, all-thread removal, and callback iteration under ordered event processing.
