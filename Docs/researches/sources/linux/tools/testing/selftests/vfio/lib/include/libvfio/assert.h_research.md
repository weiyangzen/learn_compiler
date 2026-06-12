# Research: sources/linux/tools/testing/selftests/vfio/lib/include/libvfio/assert.h

## Purpose
Provides assertion and ioctl-checking macros that fail the current kselftest process with formatted diagnostics.

## Important APIs/Data Structures
Defines `VFIO_LOG_AND_EXIT`, `VFIO_ASSERT_OP`, comparison/null/boolean assertions, `VFIO_FAIL`, and `ioctl_assert`.

## Control Flow
Macros evaluate expressions, print file/line/observed values and errno on failure, then exit with `KSFT_FAIL`.

## Dependencies
Depends on Linux VFIO, iommufd, PCI, list, and kselftest headers plus the libvfio implementation files in this directory.

## Integration Points
Forms the public interface consumed by VFIO selftest C programs and device-specific driver implementations.

## Risks
Assertions terminate the process rather than returning recoverable errors. Header macros can evaluate arguments and rely on Linux-specific types. ABI definitions must track kernel UAPI headers.

## Test/Build Signals
Compile-time signal is successful inclusion by tests; runtime signal comes from assertion-driven pass/fail behavior in programs using the API.
