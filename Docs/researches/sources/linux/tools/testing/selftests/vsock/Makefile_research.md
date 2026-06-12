# Research: sources/linux/tools/testing/selftests/vsock/Makefile

## Purpose
This Makefile wires the vsock VM test wrapper into kselftest and reuses the shared `tools/testing/vsock` test binary rather than rebuilding separate local sources.

## Important APIs/Data Structures
Key variables are `TOOLSDIR`, `VSOCK_TEST_DIR`, `VSOCK_TEST_SRCS`, `TEST_PROGS`, and `TEST_GEN_FILES`. The generated file is `$(OUTPUT)/vsock_test`, installed from `$(TOOLSDIR)/testing/vsock/vsock_test`.

## Control Flow
The Makefile declares `vmtest.sh` as a test program and `vsock_test` as a generated file. Building `$(OUTPUT)/vsock_test` first ensures the upstream `tools/testing/vsock/vsock_test` target is up to date, then installs it into the kselftest output directory.

## Dependencies
It depends on `../lib.mk`, the external vsock sources under `tools/testing/vsock`, and `make -C $(VSOCK_TEST_DIR) vsock_test`.

## Integration Points
This file connects the selftests/vsock wrapper to the shared vsock test implementation and the kselftest install/output conventions.

## Risks
The dependency boundary crosses out of `selftests/vsock`; changes in `tools/testing/vsock` can break this selftest. `CURDIR` is captured but not otherwise used.

## Test/Build Signals
Successful build leaves `vsock_test` in `$(OUTPUT)` and exposes `vmtest.sh` as the executable test. Failures usually show up as missing shared vsock sources, missing compiler support, or an install failure.
