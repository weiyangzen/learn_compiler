# Research: sources/linux/tools/perf/util/dsos.h

## Purpose
This header declares the DSO collection type and API used to store, find, iterate, and report DSOs associated with a perf machine.

## Important APIs/data structures
- `struct dsos` contains an rwsem, dynamically sized DSO pointer array, count, allocation size, and sortedness flag.
- Add/find APIs include `__dsos__add()`, `dsos__add()`, `dsos__find()`, and `dsos__findnew_id()`.
- Reporting and metadata APIs include `dsos__read_build_ids()`, `dsos__fprintf_buildid()`, `dsos__fprintf()`, and `dsos__hit_all()`.
- Kernel helpers include `dsos__findnew_module_dso()` and `dsos__find_kernel_dso()`.
- `dsos__for_each_dso()` exposes locked iteration with callback early exit.

## Control flow
Users initialize a `struct dsos`, add or find DSOs during event/map processing, iterate or dump the collection as needed, and call `dsos__exit()` to release references and destroy the lock. The non-underscored add/find functions manage locking; underscored add is for callers that already coordinate locking.

## Dependencies
The header depends on Linux list/rbtree headers and perf `rwsem.h`, and it forward-declares DSO, DSO ID, kernel module path, and machine types. Implementation depends on `dso.h` for object lifecycle.

## Integration points
`struct dso` stores a backpointer to its owning `struct dsos`. Machine code owns these collections, symbol/build-id code iterates them, and DSO rename/ID improvement code coordinates with the sorted flag to preserve lookup correctness.

## Risks
The collection is array-based, so insertions can move pointers and require sortedness discipline. External users must distinguish locked and unlocked helpers. Callback iteration runs under a read lock, so callbacks should avoid operations that require incompatible write locking on the same collection.

## Test/build signals
Compile coverage should verify all forward declarations match implementation signatures. Behavioral tests should cover initialization/exit, lock-managed add/find, callback early return, build-id printing skip callbacks, hit marking, and kernel/module DSO helpers.
