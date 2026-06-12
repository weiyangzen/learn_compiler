# Research: sources/linux/tools/net/ynl/ynltool/qstats.c

## Purpose

`qstats.c` implements `ynltool qstats` commands for displaying netdev queue statistics and simple queue distribution analyses.

## Important APIs and Data Structures

Global `scope` selects device or queue scope. `struct queue_balance` is declared for queue balance concepts, while the implementation primarily uses generated `netdev_qstats_get_list` responses. Important functions are `print_json_qstats()`, `print_plain_qstats()`, `qstats_dump()`, `do_show()`, `compute_stats()`, `do_balance()`, `do_hw_gro()`, and `do_qstats()`.

## Control Flow

`do_qstats()` dispatches to `show`, `balance`, `hw-gro`, or `help`. `show` parses `scope`/`group-by`, dumps qstats, and prints raw counters. `balance` dumps queue-scope stats, sorts responses by ifindex/type/id, computes min/max/mean/stddev/coefficient-of-variation/normalized-spread per queue group, and prints text or JSON. `hw-gro` estimates packet savings from hardware GRO counters.

## Dependencies

It depends on libynl, generated `netdev-user.h`, math library for `sqrt`, interface-name lookup, allocation/sorting APIs, and `main.h`.

## Integration Points

The top-level `ynltool` dispatcher calls `do_qstats()`. The Makefile links this file with `-lm` because of the statistics calculations.

## Risks

The global `scope` persists across command calls in-process. Counter presence varies by driver, so output can be sparse. Balance calculations allocate several arrays per queue group and must free all paths. HW GRO savings assumes wire packet counters are greater than or equal to aggregated packet counters.

## Test and Build Signals

Good signals are successful `qstats show`, `show scope queue`, `balance`, and `hw-gro` outputs, valid JSON mode, and clean failure messages when the netdev family or counters are unavailable.
