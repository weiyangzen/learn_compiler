# Research: sources/icecream/scheduler/jobstat.cpp

## Purpose
This file implements `JobStat`, the small arithmetic value type used by the scheduler to retain rolling compile-history statistics for hosts and submitters.

## Important APIs/Data Structures
- Constructor zero-initializes:
  - output size
  - real/user/sys compile times
  - job ID
- Field accessors:
  - `outputSize`
  - `compileTimeReal`
  - `compileTimeUser`
  - `compileTimeSys`
  - `jobId`
- Arithmetic operators:
  - `operator+=`
  - `operator-=`
  - `operator/=`

## Control Flow
1. Scheduler code builds a `JobStat` from successful `JobDoneMsg` data in `scheduler.cpp`.
2. `CompileServer` history lists and cumulative values accumulate or remove statistics using the arithmetic operators here.
3. Division is used to compute averaged values when needed.
4. Arithmetic operators explicitly reset `m_jobId` to `0` to mark aggregate values as non-single-job records.

## Dependencies
- Depends only on `jobstat.h` and primitive arithmetic types.

## Integration Points
- Used by `CompileServer` rolling histories and cumulative totals.
- Feeds the `server_speed()` heuristic in `scheduler.cpp`.
- Matching by `jobId()` supports submitter/server correlation for `matched_job_id` hints.

## Risks
- There is no overflow or divide-by-zero protection here; callers must ensure sensible ranges and valid divisors.
- Arithmetic resets `jobId`, which is intentional for aggregates but easy to overlook when debugging statistics flow.

## Test/Build Signals
- The file is simple, but scheduler performance heuristics depend on it behaving predictably.
- A good regression signal is whether cumulative and rolling statistics remain stable after many job additions/removals.
