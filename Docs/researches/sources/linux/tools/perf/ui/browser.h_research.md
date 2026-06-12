# Research: sources/linux/tools/perf/ui/browser.h

## Purpose
Declares perf's generic text UI browser abstraction used by Slang-backed list, tree, and argv-style viewers.

## Important APIs/Data Structures
Defines `struct ui_browser`, color-set constants, callback slots for refresh/write/seek/filter/dimension handling, and public functions for display, navigation, warnings, dialogs, list/rbtree/argv adapters, and initialization.

## Control Flow
The header has no runtime flow, but it defines the contract: callers populate entries and callbacks, call `ui_browser__show`, loop through `ui_browser__run`, and clean up with `ui_browser__hide`.

## Dependencies
Depends on Linux integer types, stdarg, sys/types, and forward declarations such as `struct perf_session`.

## Integration Points
Included by TUI browser implementations such as annotate and header browsers, providing a shared navigation and rendering interface.

## Risks
Callback misuse can break navigation invariants, especially `top`, `index`, `top_idx`, and `nr_entries`. The struct exposes many fields directly, so callers must maintain consistency.

## Test/Build Signals
Build signal is broad TUI code compiling against this API. Runtime signal is consistent navigation across browser users.
