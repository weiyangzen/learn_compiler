# Research: sources/linux/tools/testing/selftests/liveupdate/liveupdate.c

## Purpose
This kselftest harness validates the basic Live Update Orchestrator character device at `/dev/liveupdate`. It focuses on open/close behavior, exclusive device access, session creation semantics, duplicate session rejection, and preservation of one or more memfd file descriptors inside a LUO session.

## Important APIs/Data Structures
The file uses `FIXTURE(liveupdate_device)` with two file descriptor slots, `TEST_F` cases from `kselftest_harness.h`, and LUO ioctl payloads from `<linux/liveupdate.h>`. Local helpers `create_session()` and `preserve_fd()` wrap `LIVEUPDATE_IOCTL_CREATE_SESSION` and `LIVEUPDATE_SESSION_PRESERVE_FD`, returning negative errno values on ioctl failure.

## Control Flow
Each test opens `/dev/liveupdate`, skipping on `ENOENT`, then performs one focused assertion path. Session tests create named sessions and check either success or `EEXIST`. Memfd tests create anonymous memfds, write known strings, preserve them with tokens, close the LUO session, then seek and read the original memfd to verify data remains intact.

## Dependencies
The test depends on the liveupdate kernel UAPI, a working `/dev/liveupdate`, `memfd_create()`, and the kselftest harness. It includes only standard file, ioctl, errno, and string APIs beyond the kernel header.

## Integration Points
It integrates with the liveupdate selftest Makefile as a generated binary and exercises the user-facing LUO device ABI. The session names and tokens are test-local but must respect `LIVEUPDATE_SESSION_NAME_LENGTH` and session token semantics implemented by the kernel driver.

## Risks
The tests skip only when the device is missing; other environment or permission failures become hard failures. `create_session()` truncates names with `strncpy()`, so overly long-name behavior is not covered. The memfd preservation checks verify the original descriptor contents, not cross-kexec restoration.

## Test/Build Signals
A passing run reports kselftest pass results for the fixture cases. Expected skips occur when `/dev/liveupdate` does not exist. Failures indicate device exclusivity regressions, ioctl ABI mismatches, duplicate-name handling bugs, or preserve-fd errors.
