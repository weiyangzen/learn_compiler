# Research: sources/linux/tools/perf/ui/browsers/scripts.c

## Purpose
Implements the TUI script launcher used from perf histogram browsers, including built-in `perf script` views, configured custom scripts, and discovered perf script plugins.

## Important APIs/Data Structures
Public APIs are `attr_to_script`, `run_script`, and `script_browse`. `struct script_config` tracks menu names, command paths, the perf executable, and extra fields inferred from `perf_event_attr`.

## Control Flow
`attr_to_script` appends `perf script` field options for metrics, branch stacks, registers, and physical addresses. `list_scripts` builds menu options from built-ins, config entries under `scripts.*`, custom perf arguments, and discovered scripts. `find_scripts` scans perf's exec-path scripts directories and filters them with `check_ev_match`, which compares script record requirements with session evsels. `script_browse` builds and runs the final command through `less`.

## Dependencies
Depends on perf config, session/data reading, evlist/evsel names, symbol config, exec-path helpers, SLang terminal reset, popup/input windows, and file-descriptor directory APIs.

## Integration Points
Called by histogram context menus and retained sample browsing. It is a bridge between interactive perf UI and external script execution, using `input_name` to target the current data file.

## Risks
Shell command construction is broad and accepts configured values, script names, symbols, and user-entered arguments. Directory scanning assumes script layout and simple `-e event` parsing in `*-record` files. Terminal reset is forceful and can be fragile across shells or pagers.

## Test/Build Signals
Build depends on scripting support feature macros and libslang. Runtime checks include built-in menu entries, configured scripts, Python/Perl feature filtering, event matching, custom argument entry, and terminal restoration after command completion.
