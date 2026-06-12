# Research: sources/linux/tools/perf/scripts/perl/wakeup-latency.pl

## Purpose
`wakeup-latency.pl` estimates scheduler wakeup latency by measuring time from `sched_wakeup` to the next `sched_switch` on the target CPU.

## Important APIs and Data Structures
It uses `%last_wakeup`, min/max/total counters, handlers `sched::sched_wakeup` and `sched::sched_switch`, and lifecycle hooks.

## Control Flow
Wakeup events store a timestamp keyed by target CPU. Switch events compute latency from the stored timestamp, update min/max/total statistics, increment wakeup count, and clear the CPU slot. `trace_end` prints aggregate latency statistics.

## Dependencies
It depends on `Perf::Trace::Util::nsecs` and `avg`, plus sched tracepoint field layout.

## Integration Points
This is a perf script report for scheduler traces and demonstrates timing analysis with Perl handlers.

## Risks
The model stores only one pending wakeup per CPU, so overlapping wakeups can overwrite timestamps. It does not match by task identity, which can over- or under-estimate latency in busy systems.

## Test and Build Signals
Recording `sched:sched_wakeup` and `sched:sched_switch` should produce total, average, min, and max wakeup latency statistics.
