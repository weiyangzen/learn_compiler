# Research: sources/linux/tools/perf/ui/browsers/header.c

## Purpose
Implements a simple TUI browser for displaying perf session header information.

## Important APIs/Data Structures
Uses `ui_browser__argv_refresh`, `ui_browser__argv_seek`, local `ui_browser__argv_write`, `list_menu__run`, `ui__list_menu`, and public `tui__header_window`.

## Control Flow
The header is written to an `open_memstream`, split into newline-delimited argv entries, and displayed through the generic argv browser. The run loop supports vertical navigation through `ui_browser__run`, horizontal scrolling by changing `menu->priv` offset in steps of ten, help display, and quit keys.

## Dependencies
Depends on generic browser UI, key symbols, Slang utility headers, `perf_header__fprintf_info`, and `perf_session`.

## Integration Points
Called by perf TUI paths that need to inspect captured session/header metadata.

## Risks
`open_memstream`/allocation failures are only lightly handled; if `open_memstream` failed, later use would be unsafe. Horizontal offset is stored through `void *`, which is pragmatic but type-unsafe. The newline count determines argv allocation, so unusual header text without a final newline would need care.

## Test/Build Signals
Build signal is successful TUI build on systems with `open_memstream`. Runtime signal is header lines viewable with vertical and horizontal navigation.
