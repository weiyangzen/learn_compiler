# Research: sources/linux/tools/testing/selftests/coredump/coredump_socket_test.c

## Purpose
Tests simple socket coredumps selected by @ core_pattern, including normal kernel coredump streaming, userspace-client detection, missing listener behavior, signal/code pidfd metadata, and invalid socket path rejection.

## Important APIs/Data Structures
Uses the shared coredump fixture, set_core_pattern(), create_and_listen_unix_socket(), get_peer_pidfd(), get_pidfd_info(), sys_pidfd_open(), sys_pidfd_send_signal(), open_coredump_tmpfile(), and Unix socket accept/read loops.

## Control Flow
Tests install @/tmp/coredump.socket, fork a server, synchronize readiness, trigger either crashing_child(), abort(), or a userspace socket client, then verify server observations and parent wait/pidfd state.

## Dependencies
Needs writable core_pattern, pidfd info ioctl support, SO_PEERPIDFD, Unix sockets, tmpfs fsopen/fsmount for tmpfile paths in signal tests, and /tmp cleanup rights.

## Integration Points
Shares helpers and fixture structure with the protocol tests while focusing on the simpler @ socket stream ABI and pidfd coredump metadata.

## Risks
The test changes a global kernel coredump setting and assumes SIGSEGV maps to SEGV_MAPERR and abort() maps to SIGABRT/SI_TKILL. Missing listener tests intentionally expect no core output.

## Test/Build Signals
Pass is server exit status 0 plus parent assertions on signal status, WCOREDUMP true or false, PIDFD_INFO masks, and absence/presence of /tmp/coredump.file as appropriate.
