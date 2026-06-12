# Research: sources/linux/tools/lib/perf/include/perf/bpf_perf.h

## Purpose
Documents and declares the small public data contract for perf-stat BPF leader program bookkeeping.

## Important APIs/Data Structures
Defines `struct perf_event_attr_map_entry` with `link_id` and `diff_map_id`. Defines default pinned attr-map path `BPF_PERF_DEFAULT_ATTR_MAP_PATH` as `"perf_attr_map"`.

## Control Flow
The header has no executable control flow. Its comment describes a bpffs-pinned hashmap keyed by `struct perf_event_attr`, with values pointing to BPF link and diff-map IDs, protected by `flock` on the pinned file.

## Dependencies
Includes `linux/types.h` for `__u32`.

## Integration Points
Used by perf BPF-stat code to coordinate leader programs across perf-stat sessions without holding direct references in the attr map.

## Risks
The map stores IDs rather than references, so lifetime depends on sessions holding link references elsewhere. Concurrent access requires correct external locking. Path collisions or stale pinned maps can confuse sessions.

## Test/Build Signals
Tests should validate struct layout, default path usage, concurrent lock discipline, stale ID handling, and cleanup when the final perf-stat session exits.
