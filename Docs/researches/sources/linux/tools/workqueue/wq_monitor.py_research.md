# Research: sources/linux/tools/workqueue/wq_monitor.py

## Purpose
drgn monitoring script for Linux workqueue execution statistics.

## Important APIs/data structures
`WqStats` aggregates per-pool-workqueue stats and exposes table/JSON row formatting; `main()` handles filters, interval, and signal exit.

Observed top-level signals: `class WqStats:`, `def __init__(self, wq):`, `def dict(self, now):`, `def table_header_str():`, `def table_row_str(self):`, `def sigint_handler(signr, frame):`, `def main():`, `import signal`, `import re`, `import time`, `import json`, `import drgn`.

## Control flow
The loop samples workqueues, filters by regex, prints a table or dictionary payload, sleeps for the requested interval, and exits cleanly on SIGINT or interval zero.

## Dependencies
Requires drgn, kernel debug symbols, workqueue stat fields/constants, `list_for_each_entry`, argparse, regex, time, and signal modules.

## Integration points
Provides live observability for kernel workqueue behavior during debugging or performance analysis.

## Risks
Counter fields are kernel-version dependent and sampled without freezing the system; JSON mode currently prints Python dictionaries rather than serialized JSON text.

## Test/build signals
Run `wq_monitor.py -i 0` under drgn and confirm target workqueues print with sane totals.
