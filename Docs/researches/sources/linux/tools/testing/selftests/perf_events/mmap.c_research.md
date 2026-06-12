# Research: sources/linux/tools/testing/selftests/perf_events/mmap.c

## Purpose
Tests that perf ring-buffer and AUX mappings reject partial unmap, fixed remap, and anonymous overwrite operations that would create invalid holes, while allowing valid whole-buffer remap behavior.

## Important APIs/Data Structures
Uses `struct perf_event_attr`, `struct perf_event_mmap_page`, fixture `perf_mmap`, variants `rb` and `aux`, constants for ring-buffer, AUX, hole, and reserved-region sizes, and event source discovery under `/sys/bus/event_source/devices`.

## Control Flow
Fixture setup reserves a protected virtual region, scans event sources for a mappable event, optionally finds one with AUX support, opens it with `perf_event_open`, and maps the ring buffer and optional AUX area at fixed offsets. Tests then exercise `mremap()`, `munmap()`, and `mmap(MAP_FIXED)` against starts, middles, and ends of those mappings.

## Dependencies
Depends on perf event sources, permissions for `perf_event_open`, mmap support for selected events, optional AUX-capable events, and kselftest harness macros.

## Integration Points
Validates VM behavior for perf mappings that kernel perf and tracing users rely on.

## Risks
Systems without accessible mappable events skip. AUX coverage depends on finding an AUX-capable event. Pointer arithmetic on `void *` relies on GNU C.

## Test/Build Signals
Skips report missing perf, missing mappable events, missing permissions, or missing AUX events. Passing tests confirm invalid hole operations fail and whole-buffer remap succeeds.
