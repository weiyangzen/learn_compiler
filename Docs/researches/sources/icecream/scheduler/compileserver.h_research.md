# Research: sources/icecream/scheduler/compileserver.h

## Purpose
This header declares the scheduler’s `CompileServer` type, the central in-memory model for connected Icecream daemons, monitors, and control-line clients.

## Important APIs/Data Structures
- Nested enums:
  - `State`: `CONNECTED`, `LOGGEDIN`.
  - `Type`: `UNKNOWN`, `DAEMON`, `MONITOR`, `LINE`.
- Core identity/configuration accessors:
  - `remotePort`, `hostId`, `nodeName`, `hostPlatform`, `maxJobs`, `noRemote`, `supportedFeatures`.
- Scheduling predicates:
  - `check_remote`
  - `platforms_compatible`
  - `can_install`
  - `is_eligible_ever`
  - `is_eligible_now`
- Job and stats storage:
  - `m_jobList`
  - `m_lastCompiledJobs`
  - `m_lastRequestedJobs`
  - `m_cumCompiled`
  - `m_cumRequested`
- Local-job tracking:
  - `LocalJobInfo`
  - `m_clientLocalMap`
- Blacklist and inbound-connectivity fields:
  - `m_blacklist`
  - `m_inFd`
  - `m_inConnAttempt`
  - `m_acceptingInConnection`

## Control Flow
1. Scheduler code creates a `CompileServer` for each accepted socket.
2. The connection logs in and transitions to `LOGGEDIN`.
3. Scheduler algorithms query the declared methods to decide whether this server can take work immediately, eventually, or not at all.
4. As jobs begin and end, callers mutate the declared job/statistics containers through the public append/pop/set methods.
5. Periodic connectivity checks use the declared inbound-test methods to adjust eligibility.

## Dependencies
- Inherits from `MsgChannel` from `../services/comm.h`.
- Depends on `JobStat` and forward-declared `Job`.
- Uses `Environments` from the shared services protocol layer.

## Integration Points
- Included primarily by `scheduler.cpp` and implemented in `compileserver.cpp`.
- Acts as the type boundary between low-level network channels and high-level scheduler policy.
- Stores both operational metrics and policy inputs, so many scheduler subsystems converge on this header.

## Risks
- The class exposes many setter/getter pairs and mutable collections; correctness depends on disciplined updates by `scheduler.cpp`.
- Because it inherits transport behavior from `MsgChannel` and also stores scheduling state, transport lifetime and policy lifetime are tightly coupled.

## Test/Build Signals
- Header/API drift would immediately surface in scheduler compilation because nearly all scheduler paths depend on this type.
- Runtime validation comes from accurate host accounting, environment matching, and connectivity-state transitions.
