# Research: sources/linux/tools/perf/util/sort.c

## Purpose

`sort.c` implements perf histogram sort keys and output-field setup for report, top, diff, branch-stack, memory, and tracepoint views. It translates user-facing `--sort` and `--fields` strings into `perf_hpp_fmt` formatters, comparators, collapse functions, filters, and column metadata used by histogram rendering.

## Important APIs and Data Structures

The file defines many `struct sort_entry` instances such as `sort_comm`, `sort_dso`, `sort_sym`, `sort_srcline`, branch source/target keys, memory data-source keys, transaction keys, and annotated-data type keys. Public entry points include `setup_sorting()`, `setup_output_field()` through the internal setup path, `reset_output_field()`, `reset_dimensions()`, `sort_dimension__add()`, `output_field_add()`, `hpp_dimension__add_output()`, `sort__setup_elide()`, `perf_hpp__set_elide()`, `sort_help()`, `hist_entry__filter()`, and comparator helpers such as `sort__iaddr_cmp()`, `sort__daddr_cmp()`, `sort__dcacheline_cmp()`, and `_sort__sym_cmp()`.

Key private structures are `sort_dimension`, `hpp_dimension`, `hpp_sort_entry`, and, when libtraceevent is enabled, `hpp_dynamic_entry` for tracepoint field columns.

## Control Flow

Sorting setup starts in `setup_sorting()`. It builds sort keys with `__setup_sorting()`, optionally injects a parent key, resets dimension state, initializes default HPP output columns, parses `field_order`, allocates memory-stat columns, then synchronizes sort keys and output fields across `perf_hpp_list`.

`setup_sort_list()` tokenizes sort strings, handles grouped hierarchy levels, detects regular HPP metrics versus sort keys, and calls `sort_dimension__add()`. That function searches common, branch, memory, HPP, and dynamic tracepoint dimensions, validates sort mode, and registers the selected formatter. Each sort entry supplies comparison, optional collapse/sort overrides, formatting, filtering, and initialization behavior for histogram entries.

## Dependencies

The file depends on perf histogram and symbol infrastructure, including `hist.h`, `perf_hpp_list`, `dso`, `map`, `symbol`, `thread`, `evsel`, `evlist`, `branch`, `mem-info`, `mem-events`, `annotate`, `cgroup`, `machine`, `session`, source-line lookup, `strlist`, `strbuf`, cacheline helpers, and optional libtraceevent field parsing.

## Integration Points

This is the central integration layer between command-line sort/output options and histogram display. It updates `symbol_conf` behavior, marks `perf_hpp_list` requirements such as `parent`, `sym`, `dso`, `thread`, and `need_collapse`, and uses source-line, memory, branch, cgroup, tracepoint, and annotation subsystems to format fields.

## Risks

Sort-key prefix matching can make ambiguous short tokens dangerous if new keys are added carelessly. Mode-specific keys must stay rejected outside branch or memory mode. Dynamic tracepoint fields depend on raw record layout and optional libtraceevent support. Several sort entries cache derived data in `hist_entry`, so initialization and ownership rules must match histogram lifetimes. Global state such as `sort_order`, `field_order`, dimension `taken` bits, and parent regex setup makes repeated setup/reset sequencing important.

## Test and Build Signals

Build signals include compiling perf with and without libtraceevent, libbfd, libdw, LLVM, and memory-event support. Runtime signals include `perf report/top/diff` accepting valid sort keys, rejecting invalid or mode-incompatible keys, preserving hierarchy levels, eliding singleton filters correctly, displaying source-line and memory columns, and showing dynamic tracepoint fields only for matching tracepoint events.
