# Research: sources/linux/tools/testing/selftests/rseq/rseq-slice-hist.py

## Purpose
This Python helper analyzes trace-cmd output for rseq time-slice extension timers and prints per-task histograms of timer cancellation latency or expiration.

## Important APIs/Data Structures
`load_kallsyms()` maps kernel symbol addresses to names from `/proc/kallsyms`. `pending` tracks active timers by pointer with timestamp and command name. `histograms` stores per-command latency buckets in microseconds, using `-1` for expired timers. `OnlineHarmonicMean` tracks a harmonic mean of cancellation durations.

## Control Flow
The script opens `trace.dat` with `Trace`, iterates events on each CPU, and dispatches `hrtimer_start`, `hrtimer_cancel`, and `hrtimer_expire_entry` records. Starts are recorded only when the function symbol contains `rseq_slice_expired`; cancels compute latency and update histograms; expirations record the `EXPIRED` bucket. Finally it prints formatted per-task histograms.

## Dependencies
The script depends on Python 3, the `tracecmd` Python module, a local `trace.dat` file, and access to `/proc/kallsyms`. The comment shows expected trace collection with `trace-cmd record -e hrtimer_start -e hrtimer_cancel -e hrtimer_expire_entry -- $cmd`.

## Integration Points
It supports analysis of rseq slice behavior outside the C test binaries. It complements rseq slice tests by turning kernel hrtimer trace events into latency distributions.

## Risks
Missing kallsyms permissions can leave symbols unresolved; the handler indexes `ksyms[record.num_field("function")]` directly, so absent symbols can raise errors. The script assumes `trace.dat` exists in the current directory and that event field names match tracecmd expectations.

## Test/Build Signals
There is no build step. A useful run prints `RSEQ SLICE HISTOGRAM (us)` and per-task buckets; permission or missing-file issues are printed or raised at runtime.
