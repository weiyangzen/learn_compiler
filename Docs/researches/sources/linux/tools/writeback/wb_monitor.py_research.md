# Research: sources/linux/tools/writeback/wb_monitor.py

## Purpose
drgn monitoring script for Linux backing-device writeback and per-cgroup writeback statistics.

## Important APIs/data structures
Defines `Stats`, `WbStats`, `BdiStats`, `K()`, and a `main()` loop supporting regex filters, table/JSON mode, interval, and cgroup detail.

Observed top-level signals: `def K(x):`, `class Stats:`, `def dict(self, now):`, `def table_header_str():`, `def table_row_str(self):`, `def show_header():`, `def show_stats(self):`, `class WbStats(Stats):`, `import signal`, `import re`, `import time`, `import json`.

## Control flow
The script walks `bdi_list`, aggregates `bdi_writeback` stats, optionally prints each cgroup writeback entry, emits table/dict rows, and sleeps until interrupted.

## Dependencies
Requires drgn, kernel writeback globals/constants, list helpers, argparse, regex, time, signal, and PAGE_SHIFT conversion.

## Integration points
Used to observe kernel writeback behavior from a live kernel or dump with symbols.

## Risks
Field availability depends on kernel config, especially cgroup writeback; live stats can change during traversal.

## Test/build signals
Run `wb_monitor.py -i 0` under drgn and check that backing-device rows print without symbol errors.
