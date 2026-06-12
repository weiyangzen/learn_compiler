# Research: sources/linux/tools/perf/util/threads.h

## Purpose
Declares the thread-table container and its hashmap-backed API.

## Important APIs/Data Structures
- Primary symbols visible in this file: thread, threads_table_entry, hashmap, rw_semaphore, threads, threads__init(), threads__exit(), threads__nr(), threads__remove_all_threads(), threads__remove(), threads__for_each_thread().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
Machine code initializes the table, performs find/findnew operations while processing events, iterates for bulk work, then exits the table at teardown.

## Dependencies
- Direct includes observed in the file: "hashmap.h", "rwsem.h".
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
Couples struct thread lifecycle with hashmap and rwsem synchronization primitives.

## Risks
Consumers must not retain table-owned references without thread__get, and callbacks must follow locking expectations.

## Test/Build Signals
- Compile machine users and validate thread count, lookup, removal, and iteration behavior in synthetic event tests.
- Review build matrix coverage because this file contains preprocessor-gated paths.
