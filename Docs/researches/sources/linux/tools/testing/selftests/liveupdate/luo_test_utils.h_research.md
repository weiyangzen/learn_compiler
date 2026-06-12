# Research: sources/linux/tools/testing/selftests/liveupdate/luo_test_utils.h

## Purpose
This header defines the shared LUO kexec selftest interface. It centralizes the LUO device path, fatal error formatting, helper prototypes, and stage callback types used by the simple and multi-session tests.

## Important APIs/Data Structures
The header exposes session helpers (`luo_open_device()`, `luo_create_session()`, `luo_retrieve_session()`, `luo_session_finish()`), memfd helpers (`create_and_preserve_memfd()`, `restore_and_verify_memfd()`), state helpers (`create_state_file()`, `restore_and_read_stage()`), daemonization, and `luo_test()`. It defines `luo_test_stage1_fn` and `luo_test_stage2_fn` callback types.

## Control Flow
The header itself has no executable control flow, but its API shapes test execution: callers provide a stage 1 callback that prepares preserved state and a stage 2 callback that verifies restored state. `fail_exit()` routes fatal helper failures through `ksft_exit_fail_msg()` with function, line, and strerror text.

## Dependencies
It includes `<linux/liveupdate.h>` for LUO constants and ioctl structures, `../kselftest.h` for kselftest reporting, and basic errno/string headers.

## Integration Points
Both LUO kexec scenario files include this header. It is also the compile-time contract for `luo_test_utils.c`, ensuring all LUO selftests use the same `/dev/liveupdate` path and error convention.

## Risks
The `fail_exit()` macro always reports the current global `errno`, which can be stale if the caller passes a negative errno value without setting `errno`. The API does not encode ownership rules for returned fds beyond naming; callers must close restored/session fds correctly.

## Test/Build Signals
Build failures here indicate mismatches with the liveupdate UAPI or missing kselftest headers. Runtime behavior is observed through the C files that include this header; no standalone test target exists for the header.
