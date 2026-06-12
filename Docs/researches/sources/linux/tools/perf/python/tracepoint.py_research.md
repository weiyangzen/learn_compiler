# Research: sources/linux/tools/perf/python/tracepoint.py

## Purpose
`tracepoint.py` demonstrates reading `sched:sched_switch` tracepoint samples through the perf Python interface.

## Important APIs and Data Structures
The main functions are `change_proctitle()` and `main()`. The script uses `perf.cpu_map()`, `perf.thread_map()`, `perf.parse_events()`, `evlist.config()`, `evlist.mmap()`, `evlist.poll()`, `evlist.read_on_cpu()`, and `perf.sample_event`.

## Control Flow
It optionally changes the process title, creates CPU and thread maps, parses the sched switch tracepoint, disables unnecessary tracking, configures sample/read fields, opens and mmaps the evlist, and loops forever polling samples. Sample events are printed with previous and next task fields.

## Dependencies
It depends on the perf Python module and optionally the third-party `setproctitle` package.

## Integration Points
This is a binding example for tracepoint sampling and ring-buffer reads. It exercises tracepoint field decoding from perf into Python sample objects.

## Risks
The script runs indefinitely and requires tracepoint access permissions. It only handles `perf.sample_event` objects and silently skips other records. Tracepoint field names must match decoded sched switch sample attributes.

## Test and Build Signals
Running the script should print sched switch transitions when permissions allow tracing. Missing `setproctitle` only prints a warning.
