# Research: sources/linux/tools/testing/selftests/media_tests/Makefile

## Purpose
This Makefile builds media controller and V4L2 regression utilities used for manual device lifetime and ioctl testing.

## Important APIs/Data Structures
It sets `CFLAGS += -I../ $(KHDR_INCLUDES)` and declares `TEST_GEN_PROGS := media_device_test media_device_open video_device_test`. The generated binaries are C utilities, while the shell scripts in the directory are not listed here as kselftest programs.

## Control Flow
The Makefile includes `../lib.mk`, allowing kselftest build infrastructure to compile the three utilities against kernel headers.

## Dependencies
The build depends on media and V4L2 kernel headers, kselftest headers, a C compiler, and `../lib.mk`. Runtime device dependencies are handled by the individual utilities and scripts.

## Integration Points
The binaries support procedures described in `regression_test.txt` and are commonly run with bind/unbind loops against real media hardware.

## Risks
The Makefile only builds tools; it does not encode the manual orchestration required to expose lifetime races. Generated binaries may be present even when no suitable `/dev/media*` or `/dev/video*` device exists.

## Test/Build Signals
Successful build emits the three generated utilities. Runtime pass/fail is mostly manual: users inspect output and dmesg for use-after-free, cdev, devnode, or ioctl race symptoms.
