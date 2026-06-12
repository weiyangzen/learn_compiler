# Research: sources/linux/tools/perf/ui/tui/setup.c

## Purpose
Initializes, runs support plumbing for, and exits the SLang TUI backend.

## Important APIs/Data Structures
Exports `ui__refresh_dimensions`, `ui__getch`, `ui__init`, and `ui__exit`. Uses static resize flag, `perf_tui_eops`, `tui_helpline__set`, and external `hist_browser__init_hpp`.

## Control Flow
Initialization enables UTF-8, terminfo, screen manager, tty, keypad, signal handlers, error ops, helpline, browser primitives, progress, and HPP callbacks. Input uses `select` with optional timeout to return keys, timer events, resize events, or errors; ESC handling distinguishes raw ESC from key sequences. Exit optionally shows fatal helpline text, resets cursor/screen/tty, and unregisters errors.

## Dependencies
Depends on SLang, signals, termios, optional backtrace support, perf color/debug, browser/helpline/util/progress modules, and generic UI signal mask helpers.

## Integration Points
Called by `setup_browser` when TUI mode is selected. Provides the key/timer events consumed by all TUI browsers.

## Risks
Signal handlers perform UI teardown and exit. `ui__exit` uses `mutex_trylock`; if lock acquisition fails, screen reset may be partial. Terminal suspend/continue handling is stateful and sensitive to interrupted syscalls.

## Test/Build Signals
Runtime checks include TUI startup, key navigation, timer refresh, terminal resize, Ctrl-C cleanup, suspend/resume, fatal-error prompt, and clean terminal restoration.
