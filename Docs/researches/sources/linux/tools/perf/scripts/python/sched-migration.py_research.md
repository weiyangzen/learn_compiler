# Research: sources/linux/tools/perf/scripts/python/sched-migration.py

## Purpose
This graphical perf script visualizes scheduler migrations and runqueue load over time using scheduler tracepoints.

## Important APIs and Data Structures
`RunqueueSnapshot` represents task membership and the event that changed a CPU runqueue. Event classes encode sleep, wakeup, fork, migrate in, and migrate out colors/text. `TimeSlice` records interval start/end, per-CPU runqueues, total load, and event CPUs. `TimeSliceList` supports lookup and GUI painting. `SchedEventProxy` converts tracepoint callbacks into time slices.

## Control Flow
`trace_begin` creates a `SchedEventProxy`. Scheduler callbacks create `EventHeaders`, then call proxy methods for switches, migrations, and wakeups. The proxy updates timeslices and thread names. `trace_end` starts a wx GUI with `RootFrame`.

## Dependencies
It depends on perf Python trace utilities and `SchedGui`, including wxPython types (`wx.App`, `RootFrame`). It also uses `UserList` compatibility imports.

## Integration Points
Perf tracepoint callbacks include `sched__sched_switch`, `sched__sched_migrate_task`, `sched__sched_wakeup`, and `sched__sched_wakeup_new`. The GUI integration paints rectangles and summaries through `TimeSliceList`.

## Risks
The script is Python 2-era code adapted for Python 3; `find_time_slice` uses `/` which produces float indexes under Python 3 and can break list indexing. GUI dependencies may be unavailable in headless environments. Default mutable arguments are used in `RunqueueSnapshot` and `TimeSliceList`.

## Test and Build Signals
No unit test exists. A practical signal is that `perf script -s sched-migration.py` opens a migration window and displays runqueue intervals from sched trace data.
