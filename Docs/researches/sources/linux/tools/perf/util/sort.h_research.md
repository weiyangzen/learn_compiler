# Research: sources/linux/tools/perf/util/sort.h

## Purpose

`sort.h` declares the public contract for perf histogram sorting and output-field configuration. It exposes the sort modes, sort-key identifiers, global sort option state, and APIs used by report/top/diff and related tools to configure histogram presentation.

## Important APIs and Data Structures

The main data structure is `struct sort_entry`, which holds a column header, comparator, collapse comparator, sort comparator, snprintf formatter, filter hook, initializer hook, and histogram column-width index. `enum sort_mode` selects normal, branch, memory, top, diff, or tracepoint behavior. `enum sort_type` enumerates common, branch-stack, and memory-mode sort dimensions.

Public declarations include `setup_sorting()`, `setup_output_field()`, `reset_output_field()`, `sort__setup_elide()`, `perf_hpp__set_elide()`, `sort_help()`, `is_strict_order()`, `hpp_dimension__add_output()`, `reset_dimensions()`, `sort_dimension__add()`, `output_field_add()`, address/data-cacheline comparators, `_sort__sym_cmp()`, `hist_entry__srcline()`, and `sort__comm_nodigit_len()`.

## Control Flow

Callers set global option strings such as `sort_order`, `field_order`, `parent_pattern`, and `ignore_callees_regex`, then invoke `setup_sorting()` to populate `perf_hpp_list`. During histogram rendering, registered `struct sort_entry` hooks are called through HPP format wrappers to compare, collapse, initialize, filter, and print each `hist_entry`.

## Dependencies

The header depends on `<regex.h>`, `<stdbool.h>`, and `hist.h` for histogram data structures. It forward-declares `struct option`, `struct perf_env`, `struct evlist`, and `struct tep_handle` to avoid pulling in the full command and tracepoint dependency graph.

## Integration Points

This header is consumed by perf report, top, diff, stream comparison, and other histogram code that needs to add sort dimensions or inspect known sort entries. It also exposes common `sort_entry` objects for code paths that directly recognize symbol, DSO, parent, source-line, branch, or type columns.

## Risks

The enum values index static arrays in `sort.c`, so reordering or inserting values must preserve the branch and memory sentinel layout. The header exposes mutable global state, making sequencing between option parsing, setup, reset, and report generation significant. Hook signatures must stay aligned with `perf_hpp_fmt` and `hist_entry` expectations.

## Test and Build Signals

Build signals include all users compiling after sort-key enum or API changes. Runtime signals include command-line `--sort`, `--fields`, parent filtering, branch mode, memory mode, and diff mode continuing to register the expected columns and produce stable output.
