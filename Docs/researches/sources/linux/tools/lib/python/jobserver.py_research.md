# Research: sources/linux/tools/lib/python/jobserver.py

## Purpose

`jobserver.py` interacts with GNU Make's POSIX jobserver so a Python-driven subcommand can claim currently available build slots and pass an appropriate `PARALLELISM` value to a child command.

## Important APIs and Data Structures

The module defines `warn()` and class `JobserverExec`. Important fields are `claim`, `jobs`, `reader`, `writer`, and `is_open`. Main methods are `open()`, `close()`, context-manager `__enter__()` and `__exit__()`, and `run()`.

## Control Flow

`open()` checks `MAKEFLAGS` for jobserver options, handles both GNU Make FIFO syntax and numeric file descriptors, opens a nonblocking read side, drains all available tokens, stores them in `jobs`, and sets `claim` to token count plus one for the parent process's reserved slot. `close()` writes claimed tokens back. `run()` ensures slots are opened, sets `PARALLELISM` when a valid claim exists, and invokes `subprocess.call()`.

## Dependencies

The module depends on `errno`, `os`, `subprocess`, and `sys`. It also relies on `/proc/self/fd` for safely duplicating numeric read file descriptors.

## Integration Points

This helper is intended for kernel build-time tools that internally parallelize work while respecting the top-level `make -j` limit. It can be used directly or through a context manager to ensure tokens are returned.

## Risks

Malformed `MAKEFLAGS`, invalid file descriptors, unreadable FIFOs, empty tokens, or read errors disable claiming and emit warnings. Failing to call `close()` after a successful `open()` would leak tokens back to make, so context-manager use is safer.

## Test and Build Signals

Signals include correct parsing of `--jobserver`, `--jobserver-fds`, `--jobserver-auth`, and `fifo:` options; `PARALLELISM` being set only when claims succeed; child command exit status propagated by `run()`; and all drained tokens returned on close.
