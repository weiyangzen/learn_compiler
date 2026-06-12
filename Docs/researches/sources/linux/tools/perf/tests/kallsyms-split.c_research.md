# Research: sources/linux/tools/perf/tests/kallsyms-split.c

## Purpose
This file tests that a malformed or conflicting module symbol in kallsyms does not split the main kernel kallsyms map. The target behavior is that `main_symbol1..3` remain in the primary kernel map despite a module `bad_symbol` at an overlapping address.

## Important APIs/data structures
Static fake proc files provide `version`, `modules`, and `kallsyms` contents. Important APIs are `machine__init()`, `machine__create_kernel_maps()`, `map__load()`, `maps__nr_maps()`, `machine__find_kernel_symbol_by_name()`, `machine__kernel_map()`, and `machine__exit()`.

## Control flow
`create_proc_dir()` builds a fake root directory with a `proc` subdirectory and writes the static proc files. The test installs signal handlers for cleanup, initializes a machine rooted at the fake directory, creates kernel maps, forces kallsyms loading by setting `symbol_conf` flags, loads the kernel map, and checks there are exactly two maps: kernel and module. It then finds `main_symbol3` and asserts its map is the main kernel map.

## Dependencies
The test depends on temporary filesystem operations, signal cleanup, perf machine/map/symbol loading, and kallsyms parsing.

## Integration points
The suite is `DEFINE_SUITE("split kallsyms", kallsyms_split)`. It protects kernel symbol loading used by report/annotate paths when `/proc/kallsyms` includes module aliases or problematic symbols.

## Risks
The global `symbol_conf` fields are changed and not restored in this file. The fake root path is stored in a static template modified by `mkdtemp()`, so repeated invocation in one process may depend on external harness behavior.

## Test/build signals
Inability to create the fake root returns `TEST_SKIP`. Failures indicate map count mismatch, kallsyms load failure, missing symbol, or symbol-to-map misclassification.
