# Research: sources/linux/tools/accounting/delaytop.c

## Purpose
`delaytop.c` is an interactive userspace tool that samples per-task delay-accounting data through taskstats generic netlink and displays delay/pressure summaries similar to a top-style monitor.

## Important APIs/Data Structures
Important structures include `psi_stats` for pressure stall data, `task_info` for per-task delay counters and command names, `container_stats` for aggregate rows, `field_desc` for selectable sort fields, and `config` for runtime display options. It defines netlink helpers for generic netlink/taskstats messages, PSI paths under `/proc/pressure`, sorting macros, and display formatting constants.

## Control Flow
Startup parses options, configures terminal raw mode for interactive operation, opens a generic netlink socket, resolves the taskstats family ID, and enters a refresh loop. Each loop reads PSI stats, scans `/proc` for tasks, fetches delay stats per PID through taskstats commands, stores task rows, computes container/aggregate values, sorts by the selected field, and redraws the display. Keypress handling changes sort/display modes or exits.

## Dependencies
It depends on libc, `/proc`, terminal APIs, generic netlink headers, `linux/taskstats.h`, `linux/cgroupstats.h`, and kernel delay accounting being enabled.

## Integration Points
It is built by `tools/accounting/Makefile` and uses the same taskstats netlink family as `getdelays.c`. It integrates with kernel PSI files when present.

## Risks
Task enumeration races with process exit. Fixed limits such as `MAX_TASKS`, `MAX_CPUS`, and buffer sizes can truncate large systems. Kernel configs without taskstats, delay accounting, or PSI reduce functionality. Interactive terminal handling must restore settings on exit.

## Test/Build Signals
Build signal is successful compilation with `-Wall -Wextra`. Runtime signals include resolving the taskstats family, reading `/proc/pressure/*`, displaying task rows, accepting sort keys, and handling missing kernel support gracefully.
