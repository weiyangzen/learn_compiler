# Research: sources/linux/tools/perf/ui/browsers/map.c

## Purpose
Provides a TUI browser for symbols in a perf `struct map`, showing symbol address ranges, binding, and name, with optional search.

## Important APIs/Data Structures
Public API is `map__browse(struct map *map)`. Local `struct map_browser` embeds `struct ui_browser`, tracks the map, and stores address display width. `map_browser__write` renders one `struct symbol`; `map_browser__search` supports name or `0x` address lookup.

## Control Flow
`map__browse` scans the map DSO symbol rb-tree to count entries, compute maximum address width, and, under verbose mode, populate a kludged per-symbol browser index. `map_browser__run` shows the browser and loops until exit keys. Search updates the browser top/index to the matching symbol.

## Dependencies
Depends on ELF binding constants, perf `map`, `dso`, `symbol`, debug verbosity, UI browser helpers, helpline, and key symbols.

## Integration Points
Invoked from histogram context menus when browsing map details for the current DSO/symbol. It uses `dso__symbols(map__dso(map))` as the browser entry set and `map__find_symbol*` for lookups.

## Risks
`symbol__browser_index` uses pointer arithmetic around rb-tree storage and is explicitly marked kludgy, making it layout-sensitive. Search is disabled unless `verbose > 0` because indexes are only populated then. Invalid or stripped DSOs produce empty views.

## Test/Build Signals
Build requires TUI/browser and symbol-map support. Runtime validation is selecting "Browse map details" from report, verifying symbol rows render, `/` search works in verbose mode, and exit keys return to the histogram browser.
