# Research: sources/icecream/scheduler/scheduler.cpp

## Purpose
This file is the scheduler executable’s main implementation. It accepts daemon and monitor connections, tracks live compile servers and jobs, queues scheduling requests, selects execution hosts, receives job lifecycle notifications, exposes a control socket, and arbitrates which scheduler instance should be authoritative on the network.

## Important APIs/Data Structures
- Global state:
  - `fd2cs`: active socket-to-`CompileServer` map.
  - `css`, `monitors`, `controls`: live daemon, monitor, and text-control connections.
  - `jobs`: active scheduler-side job map keyed by scheduler job ID.
  - `job_requests`: pending queue grouped by submitter and niceness.
  - `all_job_stats`, `cum_job_stats`: rolling historical performance data.
- Queue types and helpers:
  - `struct JobRequestsGroup`
  - `create_new_job()`
  - `enqueue_job_request()`
  - `remove_job_request()`
  - `get_first_job_request()`
  - `get_next_job_request()`
- Scheduling and heuristics:
  - `server_speed()`
  - `filter_ineligible_servers()`
  - `pick_server_random()`
  - `pick_server_round_robin()`
  - `pick_server_least_busy()`
  - `pick_server_fastest()`
  - `pick_server()`
  - `empty_queue()`
- Protocol handlers:
  - `handle_login()`, `handle_relogin()`, `handle_mon_login()`
  - `handle_cs_request()`
  - `handle_job_begin()`, `handle_job_done()`
  - `handle_local_job()`, `handle_local_job_done()`
  - `handle_stats()`, `handle_ping()`
  - `handle_blacklist_host_env()`
  - `handle_line()` for the control port
- Lifecycle utilities:
  - `prune_servers()`
  - `handle_end()`
  - `handle_activity()`
  - `open_tcp_listener()`, `open_broad_listener()`

## Control Flow
1. `main()` parses CLI options, optionally daemonizes, opens the scheduler listen sockets, broadcasts scheduler identity, writes a pid file, and enters the main poll loop.
2. Each loop iteration:
   - prunes dead or stale servers with `prune_servers()`,
   - repeatedly drains runnable queued jobs through `empty_queue()`,
   - periodically rebroadcasts scheduler identity,
   - polls daemon sockets, monitor/control sockets, broadcast-discovery socket, and inbound-connectivity test sockets.
3. Daemons log in via `handle_login()`, which records host capabilities, installed environments, slot counts, and feature flags before adding them to `css`.
4. Daemons submit `GET_CS`; `handle_cs_request()` expands the request into one or more `Job` records, fills job metadata, and enqueues them by niceness.
5. `empty_queue()` walks the pending queue, uses `pick_server()` to find an eligible host, emits `USE_CS` or `NO_CS` back to the submitter, records the job on the chosen server, and marks environment-install activity when needed.
6. Later, `JOB_BEGIN` and `JOB_DONE` messages update per-job state, host histories, aggregate speed statistics, and monitor notifications. On completion the job is removed from the host list and `jobs` map.
7. `handle_end()` is the main cleanup path for disappearing daemons, monitors, and control sessions; it tears down queued jobs, active jobs, blacklist references, and monitor state.

## Dependencies
- Internal modules:
  - `compileserver.h`, `job.h`, `jobstat.h`, `scheduler.h`.
  - shared services protocol/logging/utilities from `../services/comm.h`, `job.h`, `logging.h`, `util.h`, `getifaddrs.h`.
- System facilities:
  - polling, sockets, broadcast UDP, pid files, signals, `daemon()`, user/group switching.

## Integration Points
- Receives `LOGIN`, `GET_CS`, `JOB_BEGIN`, `JOB_DONE`, `STATS`, and blacklist messages from Icecream daemons.
- Sends `USE_CS`, `NO_CS`, `ConfCSMsg`, and monitor notifications back to participants.
- Exposes a separate text control port with commands such as `listcs`, `listjobs`, `internals`, and block/unblock operations.
- Uses `CompileServer` job histories and `JobStat` aggregates to implement the `FASTEST` algorithm.
- Participates in multi-scheduler coordination through broadcast announcements and preferred-scheduler detection.

## Risks
- Global mutable state is extensive; cleanup and error paths must keep `jobs`, `job_requests`, host job lists, and monitor views consistent.
- `empty_queue()` interleaves fairness, priority, environment availability, and fallback-to-submitter logic; small changes can shift cluster-wide scheduling behavior.
- `handle_end()` for daemons aggressively deletes queued and active jobs, which is necessary, but any missed list/map removal would leave dangling raw pointers.
- The `FASTEST` heuristic depends on compressed historical assumptions and penalization rules that are intentionally heuristic rather than exact.
- Broadcast-based scheduler arbitration is inherently race-prone on unstable networks or mixed-version fleets.

## Test/Build Signals
- This is the scheduler binary’s core source and is exercised by any integration test involving daemon login, job distribution, or monitor/control operations.
- Runtime signals include:
  - successful scheduler discovery and login,
  - queue draining under different algorithms,
  - stale-host pruning,
  - consistent `JOB_BEGIN`/`JOB_DONE` monitor output,
  - correct control-port command responses.
- The `-a/--algorithm` handling and algorithm-specific helper functions make A/B behavioral tests especially valuable.
