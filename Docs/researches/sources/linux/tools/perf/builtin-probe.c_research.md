# Research: sources/linux/tools/perf/builtin-probe.c

## Purpose

`builtin-probe.c` implements `perf probe`, which creates, deletes, lists, and describes kprobe/uprobe events from user-facing probe definitions. With DWARF support it also shows source lines and available variables at probe points. It can target the running kernel, modules, executables, namespace contexts, probe caches, and bootconfig output.

## Important APIs and Data Structures

- `cmd_probe()` initializes and cleans command state, then calls `__cmd_probe()`.
- `params` is a heap-allocated singleton carrying the selected command, list/uprobe flags, target path/module, namespace info, filters, line range, and up to `MAX_PROBES` parsed `struct perf_probe_event` entries.
- `parse_probe_event()` fills the next `perf_probe_event` using current target/uprobe/ns settings and `parse_perf_probe_command()`.
- `params_add_filter()` builds an OR-combined `struct strfilter` for list/delete/function/variable filtering.
- `perf_add_probe_events()` converts high-level probe events into trace events, optionally prints definitions, applies events, and displays usage hints.
- `perf_del_probe_events()` deletes matching kernel and uprobe events or purges probe caches.

## Control Flow

`cmd_probe()` allocates `params`, initializes the line-range object, invokes `__cmd_probe()`, and cleans all parsed events, filters, target strings, and namespace references.

`__cmd_probe()` defines all command options and marks mutually exclusive commands. Parsing callbacks set the active command, parse probe definitions, set filters, set module/executable targets, configure namespace context, or parse line/variable requests. Positional arguments are treated as an implicit add command unless another non-add command was already selected.

After parsing, the command validates symbol arguments, initializes default max probe count, adjusts vmlinux build-id behavior for offline display commands, and dispatches by command: list existing events, show functions, show source lines, show variables, delete events, show definitions, or add events.

Adding probes initializes symbol maps, converts perf probe events, either prints trace definitions or applies them, then reports each created event and prints a short usage hint. Deleting probes either purges probe caches or opens kernel/uprobe event files, finds matching event names through the filter, deletes them, and reports removals.

## Dependencies

This file depends on probe-specific infrastructure: `util/probe-finder.h`, `util/probe-event.h`, and `util/probe-file.h`. It also uses build-id caches, strlists, strfilters, symbol configuration, namespace helpers, and parse-options. DWARF-dependent features are compiled under `HAVE_LIBDW_SUPPORT`; libtraceevent affects the post-add usage hint.

## Integration Points

- Integrates with tracefs/kprobe/uprobe event files through probe-file helpers.
- Uses probe-finder and symbol maps to translate source/function expressions into traceable probe points.
- Uses namespace resolution via `nsinfo` for target paths and target PID namespace contexts.
- Uses global `probe_conf` and `symbol_conf` for force, dry run, cache, bootconfig, demangling, source prefix, vmlinux, symfs, and inline handling.
- Uses build-id probe caches when `--cache` is requested.

## Risks

- `params` is global command state; parse callbacks rely on it being initialized and cleaned exactly once.
- `parse_probe_event()` increments `nevents` before checking the maximum, so boundary behavior must be preserved carefully if changed.
- Target ordering matters: the file rejects `-x`/`-m` placed after probe definitions because the target would not apply to those definitions.
- Add failure cleanup is subtle: failed conversion/application may already clear event internals, so `nevents` is reset to avoid double cleanup.
- Feature availability changes CLI behavior; `--line`, `--vars`, and related options are disabled without DWARF support.

## Test/Build Signals

Builds should cover DWARF-enabled and DWARF-disabled configurations, plus libtraceevent and non-libtraceevent output hints. Runtime tests should cover implicit add, repeated `--add`, `--definition`, `--del`, `--list`, `--funcs`, `--line`, `--vars`, `--exec`, `--module`, `--target-ns`, `--cache`, `--bootconfig`, dry-run behavior, target-order validation, quiet/verbose exclusivity, and filter parse errors.
