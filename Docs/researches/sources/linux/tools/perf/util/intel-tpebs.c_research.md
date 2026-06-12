# Research: sources/linux/tools/perf/util/intel-tpebs.c

## Purpose
Implements Intel TPEBS retirement-latency collection for perf stat-style events by launching a controlled helper `perf record`, reading its samples, and folding measured latency values back into evsel counts.

## Important APIs/Data Structures
Global state includes `tpebs_recording`, `tpebs_mode`, the `tpebs_results` list, helper process `tpebs_cmd`, control/ack pipes, reader thread, and mutex. `struct tpebs_retire_lat` binds a retire-latency evsel to the synthetic record event string, aggregate `struct stats`, last value, and started flag. Public APIs are `evsel__tpebs_open()`, `evsel__tpebs_read()`, and `evsel__tpebs_close()`.

## Control Flow
Open prepares all retire-latency evsels on the evlist, creates control and ack pipes, starts `perf record -W --synth=no --control=fd:... -o -` with generated event names, creates a sample-reader thread, then enables recording. The reader creates a read-mode perf session on the helper stdout and updates per-event stats from sample `weight3`, after filtering workload children. Reads optionally ping the helper, choose min/max/last/mean measured latency or fallback precomputed latency, and write a single aggregate count into CPU 0/thread 0. Close removes the evsel result and stops the helper and thread when the list becomes empty.

## Dependencies
Depends on perf evsel/evlist/session/tool/counts/stat helpers, `subcmd/run-command`, procfs helpers, pthreads, pipes, poll, mutex annotations, and Linux list/zalloc utilities.

## Integration Points
Used from evsel open/read/close paths for events with retirement latency support. It integrates with perf record's control protocol through `EVLIST_CTL_CMD_*` messages and with perf stat counters by updating `perf_counts_values` for the original evsel.

## Risks
The implementation is concurrency- and process-lifecycle-sensitive. Deadlocks are avoided by unlocking while waiting for control acks, but helper hangs or missing acks still require timeout handling. Event matching relies on pointer-encoded names (`tpebs_event_%p`), which is process-local and intentionally only for the helper session. Workload filtering reads `/proc/<pid>/status` and can race with process exit. Error paths around partially-created pipes or failed thread creation must avoid leaking descriptors or stale list entries.

## Test/Build Signals
Build requires pthread, run-command, perf session, and stat infrastructure. Runtime signals include a helper `perf record` process, control ack success, sample updates on `weight3`, and fallback warning when no samples arrive. Tests should cover multiple retire-latency evsels, inherit filtering, helper early exit, ack timeout, each `tpebs_mode`, and close ordering during evlist purge.
