# Research: sources/linux/tools/perf/python/counting.py

## Purpose
`counting.py` is a minimal example of using the perf Python binding to count events over a short busy loop.

## Important APIs and Data Structures
The key function is `main(event: str)`. It uses `perf.parse_events()`, `perf.FORMAT_TOTAL_TIME_ENABLED`, `perf.FORMAT_TOTAL_TIME_RUNNING`, `evlist.open()`, `evlist.enable()`, `evsel.read()`, and `evlist.close()`.

## Control Flow
The script parses an event list from `-e/--event`, configures read formats on each selector, opens and enables the list, performs a fixed countdown loop, disables counting, reads each CPU/thread count tuple, prints values, and closes the evlist.

## Dependencies
It depends on `argparse` and the in-tree or installed `perf` Python module.

## Integration Points
This demonstrates the lower-level perf Python API for event parsing and counter reads. It can be used as a quick smoke test for Python binding availability.

## Risks
The workload is a synthetic Python loop and does not control CPU affinity, privilege, or multiplexing. Some events may require permissions or produce per-CPU/thread combinations that differ by platform.

## Test and Build Signals
Running `python3 counting.py -e cpu-clock,task-clock` with a working perf Python module should print counter values plus enabled/running times.
