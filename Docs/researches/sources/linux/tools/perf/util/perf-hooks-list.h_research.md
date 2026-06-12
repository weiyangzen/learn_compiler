# Research: sources/linux/tools/perf/util/perf-hooks-list.h

## Purpose
`perf-hooks-list.h` is an X-macro list of hook names supported by perf's hook subsystem.

## Important APIs/data structures
The file invokes `PERF_HOOK(test)` and relies on the including file to define `PERF_HOOK`. This single hook name generates extern declarations, storage, descriptors, and the hook descriptor array in `perf-hooks.h` and `perf-hooks.c`.

## Control flow
There is no runtime control flow in this file. It is included multiple times with different `PERF_HOOK` macro definitions to expand the hook list into different code forms.

## Dependencies
It depends entirely on the including context defining `PERF_HOOK(name)`.

## Integration points
`perf-hooks.h` uses it for extern declarations and descriptor declarations; `perf-hooks.c` uses it to define hook function pointers/descriptors and populate the lookup array.

## Risks
Adding entries changes public hook names and requires no extra code, but duplicate names would generate duplicate symbols. The file has no include guard by design because it must be included repeatedly.

## Test/build signals
Build failures catch duplicate or invalid hook identifiers. Runtime tests should verify setting, getting, and invoking each generated hook name.
