# Research: sources/linux/tools/perf/util/intlist.c

## Purpose
Provides a small sorted set/list of unsigned long integers backed by perf's reusable rbtree-list abstraction.

## Important APIs/Data Structures
Implements `intlist__new/delete/add/remove/find/findnew/entry`. Internal callbacks allocate `struct int_node`, compare node values, and delete nodes for `struct rblist`.

## Control Flow
Construction initializes an `rblist` with integer-specific callbacks and optionally parses a comma-separated decimal list. Add/find operations delegate to `rblist__add_node`, `rblist__find`, or `rblist__findnew`; remove and delete delegate to the rblist cleanup path. Indexed lookup wraps `rblist__entry()` and converts the rb node back to `struct int_node`.

## Dependencies
Depends on `rblist.h`, Linux rbtree/container helpers, libc allocation, and errno constants.

## Integration Points
Used by perf features needing compact ordered integer membership, including KVM stat PID filtering through `struct perf_kvm_stat::pid_list`.

## Risks
Parsing uses `strtol()` but stores as unsigned long and does not explicitly check errno or negative values, so callers must validate user input expectations. The `void *` cast of integer values assumes values fit through pointer-sized storage, matching `unsigned long` but still easy to misuse with larger integer types. Duplicate behavior is inherited from `rblist`.

## Test/Build Signals
Build is straightforward C utility coverage. Useful tests construct empty and comma-list instances, reject malformed separators, verify sorted iteration and indexed lookup, confirm find-versus-findnew behavior, and remove while iterating with the safe macro from the header.
