# Research: sources/linux/tools/perf/ui/setup.c

## Purpose
Selects and initializes the active perf UI backend: stdio/pager, SLang TUI, or dynamically loaded GTK.

## Important APIs/Data Structures
Defines global `ui__lock`, `perf_gtk_handle`, and `use_browser`. Exports `setup_browser`, `exit_browser`, `stdio__config_color`, `pthread__block_sigwinch`, and `pthread__unblock_sigwinch`.

## Control Flow
`setup_browser` initializes the UI mutex, disables browser mode for non-tty/dump output, defaults to TUI, tries GTK when requested, falls back to TUI or pager/stdout, and leaves `use_browser` reflecting the result. `exit_browser` dispatches backend cleanup and destroys the mutex. GTK setup/exit uses `dlopen`/`dlsym` on `libperf-gtk.so`.

## Dependencies
Depends on dlopen, signals, tty detection, pager setup, perf debug/config color helpers, hist globals, and generic TUI `ui__init`/`ui__exit`.

## Integration Points
Called by command frontends before and after interactive reporting. GTK dynamic symbols must match `perf_gtk__init`/`perf_gtk__exit`.

## Risks
Backend fallback behavior changes user-visible output mode. Dynamic loading depends on library location and build flags. Signal mask helpers affect thread-level SIGWINCH handling and must be paired carefully.

## Test/Build Signals
Build requires conditional GTK/TUI paths to compile under feature macros. Runtime checks include non-tty fallback, forced GTK fallback to TUI, TUI init failure fallback to pager, color config, and clean backend exit.
