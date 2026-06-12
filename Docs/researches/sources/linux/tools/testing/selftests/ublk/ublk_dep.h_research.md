# Research: sources/linux/tools/testing/selftests/ublk/ublk_dep.h

## Purpose
Provides compatibility definitions for ublk selftest/userspace code when newer ublk ioctl and feature constants are not available from the installed headers.

## Important APIs/Data Structures
Defines fallback ioctl numbers `UBLK_U_IO_REGISTER_IO_BUF` and `UBLK_U_IO_UNREGISTER_IO_BUF` using `_IOWR` with `struct ublksrv_io_cmd`. Also defines feature bits `UBLK_F_USER_RECOVERY_FAIL_IO` and `UBLK_F_ZONED` when absent.

## Control Flow
This header has no runtime control flow. Preprocessor guards only define missing symbols and leave existing kernel-header definitions untouched.

## Dependencies
Depends on the including translation unit having appropriate ioctl macro and ublk command structure declarations available. It is designed to be included by ublk userspace selftest sources.

## Integration Points
Decouples the selftest code from host header freshness, allowing tests for newer ublk features to compile against older system headers as long as the target kernel/userspace support exists.

## Risks
Fallback numeric definitions must stay synchronized with upstream ublk ABI values. If an installed header defines incompatible symbols, this header will not override them. It does not validate actual kernel support at runtime.

## Test/Build Signals
Build signal is successful preprocessing/compilation of ublk tests that reference these constants. Runtime support still has to be verified by feature probes or ioctl results elsewhere.
