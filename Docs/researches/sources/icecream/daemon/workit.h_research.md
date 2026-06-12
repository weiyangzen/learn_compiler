# Research: sources/icecream/daemon/workit.h

## Purpose
This header defines the worker-side exception and statistics contract used by the daemon compile executor in `workit.cpp`.

## Important APIs/Data Structures
- `class myexception`: lightweight exception carrying an integer Icecream exit code via `exitcode()`.
- `namespace JobStatistics::job_stat_fields`:
  - `in_compressed`
  - `in_uncompressed`
  - `out_uncompressed`
  - `exit_code`
  - `real_msec`
  - `user_msec`
  - `sys_msec`
  - `sys_pfaults`
- `extern int work_it(...)`: main compile worker entrypoint used by `serve.cpp`.

## Control Flow
1. `serve.cpp` includes this header to size and interpret the worker statistics array.
2. `work_it()` fills the fields in the documented order.
3. `serve.cpp` and then `daemon/main.cpp` read those fields back and translate them into scheduler-visible `JobDoneMsg` metrics.

## Dependencies
- Includes `job.h` for `CompileJob`.
- Forward-declares `MsgChannel` and `CompileResultMsg`.
- Uses standard exception and string types plus `sys/types.h`.

## Integration Points
- Shared by `serve.cpp` and `workit.cpp`.
- Provides the only typed documentation in this subset for how compile metrics are encoded across the helper-process pipe.

## Risks
- The statistics array is positional rather than structured; any mismatch between producers and consumers would silently corrupt reported metrics.
- `myexception` carries only an integer code, so contextual error details must be communicated separately through logs or protocol messages.

## Test/Build Signals
- Header changes ripple directly into both compile execution and scheduler accounting paths.
- A useful regression signal is whether job byte counts, timings, and exit codes still match expected `JobDoneMsg` fields after refactors.
