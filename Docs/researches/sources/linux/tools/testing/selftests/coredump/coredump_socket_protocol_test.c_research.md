# Research: sources/linux/tools/testing/selftests/coredump/coredump_socket_protocol_test.c

## Purpose
Tests the socket-based coredump request/ack protocol selected by @@ core_pattern, including kernel delivery, userspace handling, reject paths, invalid flag combinations, unknown flags, invalid ack sizes, signal metadata, and path validation.

## Important APIs/Data Structures
Uses FIXTURE(coredump), set_core_pattern(), create_and_listen_unix_socket(), read_coredump_req(), check_coredump_req(), send_coredump_ack(), read_marker(), get_peer_pidfd(), get_pidfd_info(), sys_pidfd_open(), and linux/coredump.h protocol flags and marks.

## Control Flow
Each fixture test saves core_pattern, starts a Unix socket coredump server, synchronizes readiness via socketpair, forks a crashing child, inspects pidfd coredump state, and then verifies either coredump bytes, protocol markers, or WCOREDUMP status depending on the ack sent by the server.

## Dependencies
Requires write access to /proc/sys/kernel/core_pattern, AF_UNIX sockets, SO_PEERPIDFD, PIDFD_GET_INFO, pidfd_open, Linux coredump socket protocol support, and permission to create /tmp/coredump.socket and /tmp/coredump.file.

## Integration Points
Builds on coredump_test.h/helper routines and validates the kernel's new @@ socket protocol ABI against pidfd coredump metadata and user-visible wait status.

## Risks
Global core_pattern mutation, /tmp path collisions, missing pidfd info fields, or incomplete cleanup can affect the host. Protocol-size tests deliberately send malformed acks, so failures distinguish kernel marker behavior from server setup errors.

## Test/Build Signals
Pass requires the coredump server child to exit 0 and the parent assertions on WCOREDUMP, PIDFD_INFO_COREDUMP, coredump_signal, coredump_code, and marker values to hold.
