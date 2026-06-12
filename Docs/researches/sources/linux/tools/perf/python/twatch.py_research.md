# Research: sources/linux/tools/perf/python/twatch.py

## Purpose
`twatch.py` is an experimental perf Python example that watches thread lifetime and optional context-switch records using a dummy software event.

## Important APIs and Data Structures
The main function is `main(context_switch=0, thread=-1)`. It constructs `perf.cpu_map`, `perf.thread_map`, a `perf.evsel` configured with `TYPE_SOFTWARE` and `COUNT_SW_DUMMY`, and a `perf.evlist`.

## Control Flow
The script opens the dummy event over CPU/thread maps, adds it to an evlist, mmaps buffers, and loops forever polling. For each CPU with an available event, it prints sample CPU, PID, TID, and the event object.

## Dependencies
It depends on the perf Python module and kernel support for the selected record options.

## Integration Points
This file demonstrates manual `evsel` construction rather than parsing event strings. It is a reference for consumers that want lifecycle records without hardware counting side effects.

## Risks
No command-line parser is implemented despite comments suggesting useful parameters. It runs indefinitely. Record behavior varies depending on `context_switch` and target thread settings.

## Test and Build Signals
A smoke test is running it and observing task-related records. Enabling `context_switch=1` with a specific thread can validate switch record handling.
