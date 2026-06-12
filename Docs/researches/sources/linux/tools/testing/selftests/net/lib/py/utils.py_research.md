# Research: sources/linux/tools/testing/selftests/net/lib/py/utils.py

## Purpose
`utils.py` provides Python utility primitives for networking selftests: command execution, background process management, deferred cleanup, tool wrappers, BPF tracing output parsing, random port allocation, and polling helpers.

## Important APIs/Data Structures
- `cmd` runs a command locally, remotely through a host object, or inside a network namespace.
- `bkg` is a context manager for background commands, with readiness/wait file descriptor coordination.
- `defer` appends cleanup callbacks to `GLOBAL_DEFER_QUEUE` when armed by `ksft.py`.
- `tool`, `ip`, `bpftool`, `ethtool`, and `bpftrace` wrap common command-line tools and optional JSON parsing.
- `rand_port`, `rand_ports`, `wait_port_listen`, `wait_file`, and `fd_read_timeout` provide common polling/allocation utilities.
- Exceptions `CmdInitFailure` and `CmdExitFailure` include the command object representation.

## Control Flow
`cmd.__init__` normalizes the command, optionally prefixes namespace execution, sets up readiness pipes, starts `subprocess.Popen`, waits for ready messages if requested, and processes immediately unless in background mode. `bkg.__exit__` terminates or waits depending on configuration. Defer objects are queued and later flushed by `ksft.py`.

## Dependencies
It depends on Python standard modules, Linux `/proc/net` socket tables, command-line tools (`ip`, `bpftool`, `ethtool`, `bpftrace`), and optional remote host objects with a `cmd()` method.

## Integration Points
This module is the command backbone for `lib/py` tests, `bpf.py`, `netns.py`, and `nsim.py`. Its `KSFT_READY_FD`/`KSFT_WAIT_FD` protocol matches `ksft.h`.

## Risks
String commands with spaces are split naively when `shell` is not requested, so complex quoting needs explicit lists or shell mode. Background shell termination may not kill grandchildren. Defer use outside an armed test raises immediately.

## Test/Build Signals
Successful use returns `cmd` objects with `ret == 0` or parsed JSON. Failures provide stdout/stderr in exception text. `wait_port_listen` and `wait_file` time out with exceptions.
