# Research: sources/linux/tools/perf/builtin-daemon.c

## Purpose

This file implements `perf daemon`, a manager for long-running `perf record` sessions defined in perf config. It can start a background daemon, list sessions, signal sessions, stop the daemon, and ping session control FIFOs.

## Important APIs and Data Structures

`enum daemon_session_state` tracks `OK`, `RECONFIG`, and `KILL` states during config reloads. `struct daemon_session` stores one managed session's base directory, name, `perf record` arguments, control FIFO path, pid, list node, state, and start time. `struct daemon` stores config paths, base directory, session list, output stream, perf executable path, signal fd, and daemon start time.

Config parsing is split between `server_config()` and `client_config()`. Session lifecycle helpers include `daemon_session__run()`, `daemon_session__kill()`, `daemon__reconfig()`, `daemon__kill()`, and `daemon__exit()`. IPC helpers include UNIX socket setup, command send/receive, session listing, session signaling, and session pinging.

## Control Flow

`cmd_daemon()` parses global options and dispatches `start`, `signal`, `stop`, `ping`, or default list mode. `__cmd_start()` resolves config, loads server config, optionally daemonizes with `go_background()`, opens the control socket, watches config changes with inotify, sets up `signalfd` for child exits, then enters a poll loop. Each loop applies pending reconfiguration, handles client socket commands, reloads config on file close-write, and reaps session children.

`daemon_session__run()` creates a session directory, forks, redirects child stdio to `output`, creates `control` and `ack` FIFOs, constructs a `perf record --control=fifo:control,ack ...` command, splits it to argv, and `execve()`s the perf executable. Reconfiguration marks all sessions `KILL`, reloads config to turn current sessions back to `OK` or `RECONFIG`, then kills removed or changed sessions and starts new sessions.

Client commands resolve the same config/base, connect to `BASE/control`, write a fixed-size `union cmd`, and stream the server response to stdout.

## Dependencies

The file depends on perf config and path helpers, fdarray polling, filesystem helpers, UNIX sockets, inotify, signalfd, fork/exec/wait, FIFOs, file locking, signal handling, and perf executable path lookup. It uses list helpers and allocation helpers from perf/linux utility code.

## Integration Points

The daemon consumes `daemon.base` and `session-<name>.run` config variables. It launches the same perf executable with the `record` subcommand and FIFO control options. Its user-visible control surface is the `perf daemon` builtin and the generated base directory containing `control`, `lock`, daemon `output`, and per-session directories.

## Risks

The daemon relies on shell-like argument splitting of a constructed command string, so session `run` values must remain compatible with `argv_split()`. Config reloads kill and restart changed sessions, which can interrupt recording. The lock file prevents multiple daemons per base but depends on advisory locking. Socket path length can exceed `sockaddr_un.sun_path`. Child exec uses `execve(daemon->perf, argv, NULL)`, so the environment is empty for managed sessions. Several diagnostics contain typos but do not affect behavior.

## Test and Build Signals

Build coverage requires UNIX socket, inotify, signalfd, fdarray, and config support. Runtime tests need a config with `daemon.base` and at least one `session-name.run`. Useful checks are `perf daemon --config file start --foreground`, default `perf daemon --config file` list mode, `perf daemon --config file ping`, `perf daemon --config file signal --session name`, config reload after editing the file, and `perf daemon --config file stop`. The base directory should show lock, output, control socket, and per-session output/control/ack files.
