# Research: sources/linux/tools/perf/ui/ui.h

## Purpose
Declares generic perf UI setup, teardown, backend globals, TUI hooks, color config, and SIGWINCH mask helpers.

## Important APIs/Data Structures
Declares `ui__lock`, `perf_gtk_handle`, `use_browser`, `setup_browser`, `exit_browser`, conditional `ui__init`/`ui__exit`, `ui__refresh_dimensions`, `stdio__config_color`, and pthread SIGWINCH helpers.

## Control Flow
Command frontends call setup before UI work and exit afterward. TUI-specific functions are real only when `HAVE_SLANG_SUPPORT` is enabled; otherwise inline stubs return failure/no-op.

## Dependencies
Includes perf mutex, bool, and compiler attributes.

## Integration Points
Used by setup, TUI/GTK utilities, helpline/progress code, and browser modules needing global UI state.

## Risks
Global `use_browser` controls many behavior branches and must be initialized consistently. Stubbed TUI functions make feature-matrix behavior dependent on compile flags.

## Test/Build Signals
Build tests should cover with and without SLang support. Runtime checks include correct backend selection and dimension refresh in TUI mode.
