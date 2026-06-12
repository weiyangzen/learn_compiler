# Research: sources/icecream/scheduler/jobstat.h

## Purpose
This header declares `JobStat`, the scheduler’s compact statistics container for completed jobs and aggregated host performance history.

## Important APIs/Data Structures
- Stored metrics:
  - `m_outputSize`
  - `m_compileTimeReal`
  - `m_compileTimeUser`
  - `m_compileTimeSys`
  - `m_jobId`
- Public API:
  - getters/setters for each field
  - `operator+=`, `operator-=`, `operator/=`
- Inline free operators:
  - `operator+`
  - `operator-`
  - `operator/`

## Control Flow
1. Callers populate a fresh `JobStat` with one job’s output size and timings.
2. Histories and cumulative counters combine or remove those values using the declared arithmetic operators.
3. Scheduler heuristics read the resulting aggregates to estimate host speed.

## Dependencies
- Pure header-level data structure with no external module dependencies beyond standard integral types.

## Integration Points
- Included by `compileserver.h` and used throughout scheduler accounting.
- The inline free operators make the type convenient for cumulative-update code in `scheduler.cpp`.

## Risks
- The type stores only a narrow slice of performance information; scheduler heuristics built on it necessarily ignore other factors such as queue latency or environment-install overhead.
- Because the data members are unsigned, subtraction assumes callers only remove previously added values.

## Test/Build Signals
- Stable compilation across scheduler files is the build signal.
- Runtime validation appears in reasonable `server_speed()` calculations and monitor statistics over time.
