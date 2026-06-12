# Research: sources/linux/tools/testing/selftests/pidfd/Makefile

## Purpose
Builds the pidfd selftest suite and one extended helper executable.

## Important APIs/Data Structures
Adds `-g $(KHDR_INCLUDES) $(TOOLS_INCLUDES) -pthread -Wall` to `CFLAGS`. Declares generated programs including `pidfd_test`, `pidfd_fdinfo_test`, `pidfd_open_test`, `pidfd_poll_test`, `pidfd_wait`, `pidfd_getfd_test`, `pidfd_setns_test`, `pidfd_file_handle_test`, `pidfd_bind_mount`, `pidfd_info_test`, `pidfd_xattr_test`, `pidfd_setattr_test`, and `pidfd_autoreap_test`. Declares `TEST_GEN_PROGS_EXTENDED := pidfd_exec_helper`.

## Control Flow
The generic kselftest `lib.mk` builds all listed test binaries and the extended helper.

## Dependencies
Depends on pthreads, kernel UAPI headers, tools includes for clone3 helpers, and the kselftest build system.

## Integration Points
Registers pidfd syscall, pidfs, namespace, wait, poll, fdinfo, file-handle, xattr, setattr, and autoreap coverage with kselftest.

## Risks
The suite covers newer kernel APIs, so older kernels may build but skip or fail individual runtime cases depending on syscall and ioctl support.

## Test/Build Signals
Build success produces all generated pidfd binaries plus `pidfd_exec_helper`; runtime results come from each program's kselftest output.
