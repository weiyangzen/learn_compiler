# Research: sources/linux/tools/perf/tests/maps.c

## Purpose
This file tests `struct maps` overlap handling. It verifies merging a broad kcore map around existing BPF program maps and inserting overlapping maps that split or eclipse existing maps.

## Important APIs/data structures
Local `struct map_def` describes expected map name/start/end triples. Important APIs are `maps__new()`, `dso__new_map()`, `map__set_start()`, `map__set_end()`, `maps__insert()`, `maps__merge_in()`, `maps__fixup_overlap_and_insert()`, `maps__for_each_map()`, `maps__nr_maps()`, and refcount access through `map__refcnt()`.

## Control flow
`check_maps()` compares actual map count, ordering, ranges, DSO names, and refcounts against expected arrays. `test__maps__merge_in()` inserts three BPF maps, merges a large kcore map that fills gaps, verifies a hidden kcore map changes nothing, then merges a third kcore map that extends the range. `test__maps__fixup_overlap_and_insert()` inserts an overlapping map that splits an existing map, then inserts a wider map that covers and removes another map.

## Dependencies
It depends on perf map/maps/DSO internals and Linux kernel-style array/assert helpers. There are no host-kernel runtime dependencies.

## Integration points
`suite__maps` contains cases for the merge-in and overlap-fixup interfaces. These protect map interval handling used by symbolization and kcore/BPF map integration.

## Risks
The tests assert refcount is exactly 1 for each final map, so ownership changes can break them even when intervals are correct. Expected ordering follows maps iteration order.

## Test/build signals
On mismatch, the test prints expected and actual map ranges, names, and refcounts. Passing means interval splitting, gap filling, and eclipse removal behave as expected.
