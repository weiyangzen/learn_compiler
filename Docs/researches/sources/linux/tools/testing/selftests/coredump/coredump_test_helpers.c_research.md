# Research: sources/linux/tools/testing/selftests/coredump/coredump_test_helpers.c

## Purpose
Implements shared coredump test utilities for intentional crashes, detached tmpfs creation, Unix socket setup, core_pattern writes, pidfd information, coredump protocol framing, and epoll-based coredump copying.

## Important APIs/Data Structures
Defines do_nothing(), crashing_child(), create_detached_tmpfs(), create_and_listen_unix_socket(), set_core_pattern(), get_peer_pidfd(), get_pidfd_info(), recv_marker(), read_marker(), read_coredump_req(), send_coredump_ack(), check_coredump_req(), open_coredump_tmpfile(), and process_coredump_worker().

## Control Flow
Helpers perform setup/teardown primitives, then protocol helpers peek request sizes, read bounded coredump_req payloads, send size-controlled coredump_ack values, and optionally stream socket data through nonblocking epoll into a core file.

## Dependencies
Depends on pthreads, fsopen/fsconfig/fsmount wrappers, Linux coredump and pidfd UAPI, SO_PEERPIDFD, PIDFD_GET_INFO ioctl, O_TMPFILE, epoll, and AF_UNIX sockets.

## Integration Points
Linked into all coredump generated programs by the Makefile; this file centralizes protocol parsing and environment mutation used by the tests.

## Risks
crashing_child() deliberately spawns 128 paused threads before a NULL dereference. set_core_pattern() writes a global sysctl, and create_detached_tmpfs() leaks fd_context on early fsconfig failure in this implementation path.

## Test/Build Signals
Helper failures are reported through false/-1 returns and stderr; tests convert them into harness assertion failures or child exit failures.
