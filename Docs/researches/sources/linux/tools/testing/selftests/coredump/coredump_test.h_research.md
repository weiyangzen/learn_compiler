# Research: sources/linux/tools/testing/selftests/coredump/coredump_test.h

## Purpose
Defines the shared fixture and helper API used by all coredump selftest binaries.

## Important APIs/Data Structures
Provides FIXTURE(coredump) with original_core_pattern, pid_coredump_server, and fd_tmpfs_detached; declares crash, socket, pidfd, protocol, tmpfile, and worker helpers; and defines wait_and_check_coredump_server().

## Control Flow
The header supplies declarations only, except the inline wait helper that waits for the server child, clears the fixture pid, and asserts normal exit status 0.

## Dependencies
Includes linux/coredump.h, kselftest_harness.h, and ../pidfd/pidfd.h, so it depends on coredump UAPI definitions and pidfd helper declarations.

## Integration Points
It is the contract between coredump_socket_test.c, coredump_socket_protocol_test.c, stackdump_test.c, and coredump_test_helpers.c.

## Risks
Fixture layout must match helper-side assumptions. The inline helper uses harness ASSERT macros, so it is tied to kselftest metadata and should not be reused outside harness tests.

## Test/Build Signals
Build success confirms declarations match helper definitions; runtime failures usually surface through wait_and_check_coredump_server() if a server child exits nonzero.
