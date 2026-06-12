# Research: sources/linux/tools/testing/selftests/cgroup/wait_inotify.c

## Purpose
This small helper program waits for an inotify `IN_MODIFY` event on a specified cgroup file. Shell tests can use it to block until kernel cgroup state changes are visible through file modification notifications.

## Important APIs/Data Structures
The program uses global `file` and `verbose` variables, `fail_message()`, an inotify fd, and a single `struct pollfd`. The optional `-v` mode reads and prints the number of queued inotify events.

## Control Flow
`main()` parses `-v`, validates exactly one cgroup-file argument, opens the file to confirm it exists, creates an inotify instance, adds an `IN_MODIFY` watch, and polls until an event arrives. In verbose mode it sleeps briefly, reads events, and prints a count before exiting.

## Dependencies
It depends on Linux inotify, poll, libc file APIs, and the target file supporting modification notifications. It includes Linux and system headers directly and does not use `cgroup_util.h`.

## Integration Points
The cpuset partition-root shell script computes this helper path as `WAIT_INOTIFY`. The C tests use separate inotify helpers from `cgroup_util.c`.

## Risks
The poll timeout is 10 seconds but the loop continues after timeouts, so the program can wait indefinitely if no event arrives. `fail_message()` passes a nonliteral format to `fprintf`, but its callers use static format strings.

## Test/Build Signals
Successful execution exits 0 after the first modification event. Missing files, inotify setup failures, or poll errors exit 1. Usage errors return `-1`.
