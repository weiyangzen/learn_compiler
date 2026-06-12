# Research: sources/linux/include/trace/events/devfreq.h

## Purpose
This header defines the `devfreq` trace system for device frequency scaling. It records frequency transitions and periodic monitor samples with utilization estimates.

## Important APIs/Data Structures
Tracepoints are `devfreq_frequency` and `devfreq_monitor`. Both use `struct devfreq`, `devfreq->last_status.busy_time`, `devfreq->last_status.total_time`, and the device name. Monitor events also record `previous_freq` and profile polling interval.

## Control Flow
Frequency-change code passes new and previous frequencies; the tracepoint snapshots those values plus latest busy/total time. Monitor code passes the devfreq object and records previous frequency, utilization counters, polling interval, and device name. Print logic reports load as zero when total time is zero, otherwise `busy * 100 / total`.

## Dependencies
It includes `linux/devfreq.h` and `linux/tracepoint.h`, and uses `dev_name(&devfreq->dev)`.

## Integration Points
Devfreq governors and core code can expose scaling decisions and polling samples under `devfreq:*`, helping correlate workload, utilization, and chosen frequency.

## Risks
The load calculation is integer percentage based on the latest status counters, so precision is limited. Call sites must ensure `devfreq->profile` is valid for monitor events.

## Test/Build Signals
Signals include generated devfreq event formats, trace output with device names and nonzero polling intervals, and frequency/load records during governor-driven scaling.
