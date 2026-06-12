# Research: sources/linux/tools/perf/util/dsos.c

## Purpose
This file implements `struct dsos`, the per-machine collection of DSO pointers. It provides locked add/find/find-or-create operations, build-id reading over the collection, formatted dumps, hit marking, kernel-module DSO creation, and kernel DSO lookup.

## Important APIs/data structures
- `dsos__init()` and `dsos__exit()` initialize and purge the collection.
- `__dsos__add()` and `dsos__add()` append or sorted-insert a referenced DSO.
- `dsos__find()` and `dsos__findnew_id()` search by long or short name and DSO ID, creating a DSO on miss.
- `dsos__read_build_ids()` attempts to populate build IDs for DSOs, optionally only hit DSOs.
- `dsos__findnew_module_dso()` creates or finds kernel module DSOs using `struct kmod_path`.
- `dsos__find_kernel_dso()` finds the non-module kernel DSO.
- `dsos__for_each_dso()` provides locked iteration.

## Control flow
The collection is an array optimized for iteration and kept sorted by long name, ID, and short name when possible. Adds grow the array and either insert in sorted position or append if already marked unsorted. Finds use a binary search by long name and ID when sorted, escalating from read lock to write lock if sorting is needed; short-name finds use linear iteration. Find-or-create holds the write lock, improves existing IDs when better metadata arrives, or constructs a new DSO and inserts it. Purge drops collection ownership and releases every DSO reference.

## Dependencies
This file depends on `dso.h` for DSO lifecycle and identity, `vdso.h` for build-id filtering, namespace helpers for mount namespace entry, symbol build-id readers, and rwsem locking. It also uses perf basename/JIT map helpers for short-name generation.

## Integration points
Machine-level code uses `dsos` as the DSO registry. DSO name setters mark the collection unsorted when names change. Build-id synthesis and symbol loading use `dsos__read_build_ids()`. Kernel module mapping uses `dsos__findnew_module_dso()` to connect parsed module paths to DSO metadata.

## Risks
Locking is central: callers using underscored helpers must already hold the right lock. Sortedness can be invalidated by DSO name or ID improvement; missed invalidation would break binary search. `dso_id_empty` compares equal to incomplete IDs, which makes broad lookup convenient but can merge ambiguous DSOs. Snapshot inspection shows duplicated-looking code in the short-name callback, so compile and review signals matter.

## Test/build signals
Tests should cover add growth, sorted insert order, unsorted re-sort on find, long-name and short-name lookup, find-or-create with ID improvement, reference counts on add/find/purge, build-id reading with namespaces and hit filtering, module DSO creation, kernel DSO filtering, and callback iteration early exit.
