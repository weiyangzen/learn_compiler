# Research: sources/icecream/scheduler/job.h

## Purpose
This header defines the scheduler’s in-memory `Job` data model and its public state transitions.

## Important APIs/Data Structures
- `enum State`: `PENDING`, `WAITINGFORCS`, `COMPILING`.
- Core fields represented by accessor pairs:
  - `m_id`, `m_localClientId`
  - `m_server`, `m_submitter`
  - `m_environments`, `m_targetPlatform`
  - `m_startTime`, `m_startOnScheduler`, `m_doneTime`
  - `m_fileName`, `m_argFlags`, `m_language`
  - `m_preferredHost`, `m_minimalHostVersion`, `m_requiredFeatures`, `m_niceness`
  - `m_masterJobFor`
- Grouping helper: `appendJob()` records related jobs requested together.

## Control Flow
1. `scheduler.cpp` constructs a `Job` from incoming `GET_CS` data.
2. The job is initially `PENDING`, later moves to `WAITINGFORCS`, and finally to `COMPILING` once the assigned server confirms `JOB_BEGIN`.
3. The scheduler consults the target platform, environments, features, and niceness fields during queue handling and host selection.
4. Completion paths use timing and server/submitter fields for accounting and cleanup.

## Dependencies
- Includes `../services/comm.h` for the `Environments` type.
- Forward-declares `CompileServer`.
- Uses standard `list`, `string`, and `time_t`.

## Integration Points
- Shared between `scheduler.cpp`, `job.cpp`, and `compileserver.cpp`.
- Encodes the job-side contract used by all scheduling algorithms and monitor reporting.

## Risks
- Many fields are mutable independently; only external code guarantees consistency among state, server assignment, and timestamps.
- The header documents a race-related `doneTime` use case, which indicates subtle timing cleanup exists outside this file.

## Test/Build Signals
- Compilation of all scheduler sources depends on this header staying stable.
- Scheduler queueing, fairness, preferred-host routing, and monitor output all indirectly validate these fields at runtime.
