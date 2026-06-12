# Research: sources/linux/tools/net/ynl/ynltool/page-pool.c

## Purpose

`page-pool.c` implements the `ynltool page-pool stats` command for displaying netdev page-pool and page-pool statistics.

## Important APIs and Data Structures

`struct pp_stat` aggregates counts, live/zombie refs and bytes, allocation counters, and recycle counters per interface. `struct pp_stats_array` stores a growable array of aggregates. Key functions include `find_ifc()`, `count_pool()`, pool/stat print helpers, `aggregate_device_stats()`, `do_stats()`, and `do_page_pool()`.

## Control Flow

`do_page_pool()` dispatches to `stats`. `do_stats()` parses `group-by` and `zombies`, opens the netdev YNL socket, dumps `page_pool_get` and `page_pool_stats_get`, then either prints individual pools or aggregates by device. Output is selected by global JSON mode.

## Dependencies

It depends on libynl, generated `netdev-user.h`, interface-name lookup, allocation helpers, and `main.h` for command dispatch and JSON globals.

## Integration Points

The top-level `ynltool` dispatcher calls `do_page_pool()`. The Makefile links it with `main.c`, `json_writer.c`, generated netdev bindings, and libynl.

## Risks

`find_ifc()` grows the array after incrementing count and does not check `reallocarray()` failure. Statistics undercount recycling by design because cache/ring occupancy is unknown. Device grouping assumes ifindex is present and meaningful.

## Test and Build Signals

Good signals are successful `ynltool page-pool stats`, valid JSON with `--json`, useful output for `group-by device`, `group-by page-pool`, and `zombies`, plus clean handling when dumps fail.
