# Research: sources/icecream/daemon/main.cpp

## Purpose
This file is the main entrypoint and long-lived coordinator for the Icecream daemon (`iceccd`). It owns client connection state, scheduler connectivity, environment cache management, remote compile child lifecycle management, load reporting, and daemon startup/shutdown behavior.

## Important APIs/Data Structures
- `struct Client`: per-connection state machine covering environment creation, environment transfer, scheduler assignment, local work, and remote compile child tracking.
- `class Clients`: container helpers for active clients, including lookups by `client_id` or child PID and priority selection via `get_earliest_client()`.
- `struct Daemon`: aggregates all daemon-wide state such as sockets, cached environments, scheduler channel, load counters, and worker methods.
- Environment caches:
  - `native_environments`: locally generated compiler environments keyed by compiler plus extra files.
  - `received_environments`: remotely transferred environments keyed by `target/environment`.
- Scheduler-facing methods:
  - `send_scheduler()`
  - `reannounce_environments()`
  - `scheduler_use_cs()`
  - `scheduler_no_cs()`
  - `scheduler_get_internals()`
- Client/workflow methods:
  - `handle_get_native_env()`
  - `handle_transfer_env()`
  - `handle_compile_file()`
  - `handle_compile_done()`
  - `handle_end()`
  - `answer_client_requests()`
  - `working_loop()`

## Control Flow
1. `main()` parses daemon CLI options, resolves runtime user identity, configures logging, decides whether remote compilation is allowed, sets up signal handling, cleans cache state, opens listen sockets, and enters `Daemon::working_loop()`.
2. `working_loop()` repeatedly tries to reconnect to the scheduler and then calls `answer_client_requests()` until a termination signal flips `exit_main_loop`.
3. `answer_client_requests()` is the central poll loop. It:
   - reaps zombies,
   - promotes queued work via `handle_old_request()`,
   - sends periodic `StatsMsg` updates with `maybe_stats()`,
   - polls listen sockets, client sockets, scheduler socket, environment creation pipes, and compile child pipes.
4. New client sockets are wrapped in `MsgChannel` objects and stored as `Client` records. `handle_activity()` dispatches protocol messages such as `GET_NATIVE_ENV`, `GET_CS`, `COMPILE_FILE`, `TRANSFER_ENV`, `JOB_DONE`, and `VERIFY_ENV`.
5. When a compile request becomes local work, `handle_old_request()` calls `handle_connection()` from `serve.cpp`, moves the client to `WAITFORCHILD`, and reports `JOB_BEGIN` to the scheduler.
6. When child pipes become readable, `handle_compile_done()` or `handle_env_install_child_done()` consume result bytes, update cache or scheduler state, and then clean up through `handle_end()` or `finish_transfer_env()`.
7. Shutdown paths propagate through `handle_end()`, `clear_children()`, `close_scheduler()`, and the signal handler, which also removes the pid file.

## Dependencies
- Internal Icecream modules:
  - `serve.h` for local compile child creation.
  - `workit.h` indirectly through `serve.cpp`.
  - `environment.h` and related helpers for creating, installing, verifying, and cleaning compiler environments.
  - `load.h`, `ncpus.h`, `platform.h`, `util.h`, `getifaddrs.h` for statistics, CPU counts, platform naming, and networking utilities.
  - `logging.h`, `comm.h`, `exitcode.h` for protocol, logging, and status conventions.
- System facilities:
  - TCP and Unix domain sockets.
  - signals, polling, `waitpid`, `getrusage`, `uname`, filesystem/stat calls.
  - optional `libcap-ng` for retaining `CAP_SYS_CHROOT`.
  - `libarchive` capability probing for supported compressed environment formats.

## Integration Points
- Accepts requests from local or remote Icecream clients over Unix/TCP sockets.
- Exchanges login, stats, scheduling, and completion messages with `icecc-scheduler`.
- Launches compile workers through `serve.cpp` and environment creation/install helpers from `environment.*`.
- Reannounces environment inventory whenever installs complete or damaged environments are removed, which directly affects scheduler placement decisions.
- Exposes diagnostics to scheduler control paths via `scheduler_get_internals()` and `dump_internals()`.

## Risks
- `Client` status transitions are numerous and tightly coupled; invalid combinations can leak active slots, orphan jobs, or misreport completion to the scheduler.
- Cache eviction in `check_cache_size()` tries to avoid in-use environments with heuristics and timestamps; mistakes here can remove environments still needed by active jobs.
- `handle_end()` is a high-risk cleanup funnel because it mixes client deletion, slot accounting, scheduler notifications, and child cancellation.
- The daemon falls back to local scheduling behavior when disconnected from the scheduler; that is practical, but it creates split behavior paths that can diverge.
- Root-to-unprivileged transitions rely on correct capability handling; misconfiguration disables remote compilation or breaks chroot-based isolation.

## Test/Build Signals
- The file is the daemon target’s primary source and is compiled into `iceccd`; startup failures here block the whole daemon binary.
- Build/runtime signals are visible through CLI parsing, pid-file creation, socket setup, and scheduler login paths in `main()`.
- Integration tests that exercise environment creation, remote compile dispatch, scheduler disconnect/reconnect, and cache cleanup all flow through this file.
- The extensive `dump_internals()` and debug logging paths indicate this file is a major source of runtime observability during test failures.
