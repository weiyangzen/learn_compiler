# Research: sources/linux/tools/perf/ui/browsers/map.h

## Purpose
Declares the TUI map browser entry point.

## Important APIs/Data Structures
Forward-declares `struct map` and exposes `int map__browse(struct map *map)`.

## Control Flow
Callers pass a map selected from histogram or callchain context; implementation opens a modal-like UI browser and returns the exit key/status.

## Dependencies
No direct includes beyond guards. The implementation supplies perf map, DSO, symbol, and UI dependencies.

## Integration Points
Included by the histogram browser to add map-detail context menu actions.

## Risks
The API accepts a borrowed `struct map *`; callers must ensure it remains referenced while browsing.

## Test/Build Signals
Build signal is successful inclusion from browser code. Runtime signal is that map browsing can be launched from a selected histogram entry with a valid map.
