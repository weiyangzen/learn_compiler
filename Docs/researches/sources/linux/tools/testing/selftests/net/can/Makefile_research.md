# Research: sources/linux/tools/testing/selftests/net/can/Makefile

## Purpose
This Makefile wires the CAN selftest directory into the kselftest build system. It builds the raw CAN filter test binary and registers the shell wrapper that prepares the CAN interface.

## Important APIs and Data Structures
The key kselftest variables are `TEST_PROGS := test_raw_filter.sh` and `TEST_GEN_FILES := test_raw_filter`. `top_srcdir` points back to the Linux source root, and `CFLAGS` adds warnings, debug/optimization flags, kernel UAPI include paths, and `$(KHDR_INCLUDES)`.

## Control Flow
`make` includes `../../lib.mk`, which supplies the common kselftest rules. The generated binary target follows from `TEST_GEN_FILES`, while the script is exposed as the runnable test program through `TEST_PROGS`.

## Dependencies
The Makefile depends on the kselftest build infrastructure in `../../lib.mk`, kernel UAPI headers under `$(top_srcdir)/usr/include`, and any header paths supplied by `KHDR_INCLUDES`.

## Integration Points
`test_raw_filter.sh` is the kselftest entry point. `test_raw_filter` is the compiled helper that the script invokes after setting up a CAN interface and exporting `CANIF`.

## Risks
If the kernel headers do not match the running kernel's CAN ABI, compile success does not guarantee runtime compatibility. The `-Wl,--no-as-needed` flag is broad and inherited by this directory even though this specific binary has no obvious special linker dependency in the Makefile itself.

## Test and Build Signals
Successful build produces `test_raw_filter`. Successful kselftest discovery sees `test_raw_filter.sh` as a test program and the binary as a generated file available in the test directory.
