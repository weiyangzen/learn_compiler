# Research: sources/icecream/scheduler/compileserver.cpp

## Purpose
This file implements the scheduler’s `CompileServer` abstraction, which models a connected daemon, monitor, or control client. It stores scheduling metadata, tracks assigned jobs and local jobs, evaluates eligibility for remote work, and probes whether a daemon can accept inbound connections.

## Important APIs/Data Structures
- `CompileServer::CompileServer(...)`: initializes protocol channel state plus scheduling metadata.
- Eligibility and environment methods:
  - `check_remote()`
  - `platforms_compatible()`
  - `can_install()`
  - `is_eligible_ever()`
  - `is_eligible_now()`
- Job/accounting methods:
  - `appendJob()`
  - `removeJob()`
  - `currentJobCountRemote()`
  - `currentJobCountLocal()`
  - `submittedJobsIncrement()/Decrement()`
- Statistics/history methods:
  - `appendCompiledJob()`
  - `appendRequestedJobs()`
  - `setCumCompiled()`
  - `setCumRequested()`
- Connectivity probing:
  - `startInConnectionTest()`
  - `updateInConnectivity()`
  - `isConnected()`
  - `getConnectionTimeout()`
  - `getNextTimeout()`
- Blacklist support:
  - `blacklistCompileServer()`
  - `getEnvsForBlacklistedCS()`
  - `eraseCSFromBlacklist()`

## Control Flow
1. Construction starts each connection in `CONNECTED` state with neutral load, no remote port, no jobs, and no established host ID.
2. After login, scheduler code fills identity, platform, feature, and environment fields and calls `pick_new_id()`.
3. Scheduling decisions consult `is_eligible_ever()` and `is_eligible_now()`, which combine capacity, load, chroot capability, protocol version, feature support, environment availability, blacklist entries, and incoming-connectivity status.
4. When a job is assigned, `appendJob()` records it and updates `m_lastPickId`; when it completes, `removeJob()` clears it.
5. The connection-testing path periodically creates a nonblocking socket back to the daemon’s advertised listener and updates `m_acceptingInConnection` with exponential backoff on failure.

## Dependencies
- Inherits from `MsgChannel` in `../services/comm.h`.
- Uses `Job`, `JobStat`, protocol constants such as `maximum_remote_protocol`, and shared logging utilities.
- Relies on socket and hostname functions from the C library for inbound connectivity checks.

## Integration Points
- `scheduler.cpp` uses this class as the concrete type for all live connections in `css`, `monitors`, and `controls`.
- Eligibility methods feed directly into server selection algorithms in `scheduler.cpp`.
- Historical job statistics maintained here are consumed by the `FASTEST` scheduling heuristic.
- Blacklist state is populated through forwarded `BLACKLIST_HOST_ENV` protocol messages from daemons.

## Risks
- `getClientLocalJobId()` indexes `m_clientLocalMap` with `operator[]`, which can create default entries on missing keys; that is convenient but can mask lookup mistakes.
- Hostname resolution for connectivity tests uses `gethostbyname()` and assumes one usable address, which is simplistic for multi-homed or IPv6-heavy deployments.
- Eligibility logic mixes many concerns; small changes can shift cluster behavior significantly.
- Local and remote slot accounting are combined with special handling for “full jobs,” so mismatched updates can distort perceived capacity.

## Test/Build Signals
- This file is exercised by scheduler tests that cover host login, eligibility, preload behavior, blacklist handling, and server-picking algorithms.
- Inbound-connectivity probing is a notable runtime signal because it can silently remove otherwise healthy daemons from consideration.
- Build validation is coupled to the scheduler executable and the shared `MsgChannel`/protocol types from `services`.
