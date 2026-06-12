# Research: sources/linux/tools/testing/selftests/liveupdate/luo_test_utils.c

## Purpose
This file provides the shared implementation for LUO kexec selftests. It wraps `/dev/liveupdate` ioctl operations, creates and restores memfd payloads, maintains a state session for stage detection, daemonizes a child to pin resources, parses `--stage`, and dispatches stage-specific callbacks.

## Important APIs/Data Structures
Key wrappers are `luo_open_device()`, `luo_create_session()`, `luo_retrieve_session()`, `luo_session_finish()`, `create_and_preserve_memfd()`, and `restore_and_verify_memfd()`. It uses `struct liveupdate_ioctl_create_session`, `struct liveupdate_ioctl_retrieve_session`, `struct liveupdate_session_preserve_fd`, `struct liveupdate_session_retrieve_fd`, and `struct liveupdate_session_finish` from `<linux/liveupdate.h>`.

## Control Flow
`luo_test()` parses the requested stage, opens the LUO device, attempts to retrieve the state session, infers detected stage from `-ENOENT` versus a valid fd, rejects mismatches, and calls either the stage 1 or stage 2 callback. Stage 1 helpers create a state session and preserved memfd without closing the session fd. Stage 2 helpers retrieve a memfd by token, read the saved stage, and validate payloads.

## Dependencies
The implementation depends on LUO UAPI headers, kselftest output/exit helpers, `memfd_create()`, `mmap()`, `ftruncate()`, `ioctl()`, `fork()`, `setsid()`, and GNU `getopt_long()`.

## Integration Points
`luo_kexec_simple.c` and `luo_multi_session.c` call into this file for all common behavior. The utility layer is the contract between individual test scenarios and the LUO kernel ABI, including name truncation to `LIVEUPDATE_SESSION_NAME_LENGTH`.

## Risks
`create_and_preserve_memfd()` closes the local memfd after preservation, relying on the LUO kernel object to hold it. The daemon loops forever by design, so interrupted tests can leave processes and sessions behind. Some error returns depend on `errno` being meaningful after multiple syscalls in a shared helper path.

## Test/Build Signals
Build success requires the liveupdate UAPI header and kselftest headers. Runtime skip occurs when the LUO device cannot be opened. Stage mismatch messages are a primary diagnostic for stale state or incorrect invocation order.
