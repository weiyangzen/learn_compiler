# Research: sources/linux/tools/testing/selftests/tdx/Makefile

## Purpose
Builds the TDX guest selftest program as a static kselftest binary.

## Important APIs/Data Structures
Sets `CFLAGS += -O3 -Wl,-no-as-needed -Wall $(KHDR_INCLUDES) -static`, declares `TEST_GEN_PROGS := tdx_guest_test`, and includes `../lib.mk`.

## Control Flow
The kselftest build system includes this file, compiles the listed program, and installs/runs it through common selftest rules.

## Dependencies
Depends on kernel headers for `linux/tdx-guest.h`, the parent selftest `lib.mk`, and a toolchain able to produce static binaries.

## Integration Points
Integrates the TDX test into `tools/testing/selftests/tdx` so `make -C tools/testing/selftests TARGETS=tdx` can build it.

## Risks
Static linking and TDX header availability are common portability risks; non-TDX systems may build but fail/skip at runtime.

## Test/Build Signals
Build signal is successful generation of `tdx_guest_test`; runtime signal comes from the harness assertions in the C file.
