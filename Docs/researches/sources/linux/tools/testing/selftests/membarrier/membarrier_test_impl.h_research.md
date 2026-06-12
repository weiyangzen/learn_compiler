# Research: sources/linux/tools/testing/selftests/membarrier/membarrier_test_impl.h

## Purpose
This header contains the shared membarrier syscall test implementation used by both single-threaded and multi-threaded test programs. It validates command availability, invalid input errors, registration requirements, and registered command success paths.

## Important APIs/Data Structures
`sys_membarrier()` wraps `syscall(__NR_membarrier, cmd, flags)`. A static `registrations` bitmask tracks expected registered commands. Test helpers cover `MEMBARRIER_CMD_QUERY`, `GET_REGISTRATIONS`, `GLOBAL`, `PRIVATE_EXPEDITED`, `PRIVATE_EXPEDITED_SYNC_CORE`, `GLOBAL_EXPEDITED`, and registration commands.

## Control Flow
The flow starts with query validation and skip on `ENOSYS` or missing `MEMBARRIER_CMD_GLOBAL`. Failure tests check invalid command/flags and unregistered expedited private commands. Success tests register private expedited, optional sync-core, and global expedited commands, then execute corresponding barriers and verify `GET_REGISTRATIONS` matches the tracked bitmask.

## Dependencies
It depends on `<linux/membarrier.h>`, syscall numbers, errno, pthread headers for users, and kselftest reporting helpers.

## Integration Points
Both `membarrier_test_single_thread.c` and `membarrier_test_multi_thread.c` include this header and call the static helpers. The multi-threaded wrapper checks behavior when another thread exists in the process.

## Risks
`test_membarrier_private_expedited_sync_core_success()` sets `cmd` to `MEMBARRIER_CMD_PRIVATE_EXPEDITED` while its name describes sync-core; this may be intentional compatibility coverage or a subtle test gap. The expected registration bitmask must stay aligned with kernel semantics.

## Test/Build Signals
Pass output is emitted for each subtest. Skips indicate disabled membarrier support or missing global command. Failures carry command, flags, errno, and expected registration details.
