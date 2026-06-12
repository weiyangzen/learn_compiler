# Research: sources/linux/tools/testing/selftests/kexec/Makefile

## Purpose

This Makefile registers and builds kexec selftests for architectures that support the covered secure-load and jump scenarios.

## Important APIs and Data Structures

- `ARCH` and `ARCH_PROCESSED` normalize x86 and ppc64le architecture names.
- On `x86` and `ppc64le`, `TEST_PROGS` includes `test_kexec_load.sh` and `test_kexec_file_load.sh`.
- `TEST_FILES := kexec_common_lib.sh` installs the shared shell library.
- For 64-bit x86, `TEST_PROGS += test_kexec_jump.sh` and `TEST_GEN_PROGS := test_kexec_jump`.
- `include ../../../scripts/Makefile.arch` supplies `IS_64_BIT`.

## Control Flow

Make computes the processed architecture, conditionally declares test scripts and helper files for supported architectures, includes architecture metadata, conditionally adds the kexec jump binary/script on 64-bit x86, then includes `../lib.mk`.

## Dependencies

It depends on the kselftest make infrastructure, `scripts/Makefile.arch`, shell scripts in the same directory, the `test_kexec_jump.c` source for x86_64, and host/kernel support for kexec.

## Integration Points

The file is the build/run entry point for `tools/testing/selftests/kexec`. It ensures the shared library is installed with the test scripts and only exposes tests for architectures with expected behavior.

## Risks

Unsupported architectures silently get no rules inside the conditional. Architecture detection and `IS_64_BIT` must match kernel build conventions. Adding new kexec tests requires careful script/helper installation so runtime sourcing works.

## Test and Build Signals

Build signals are correct script registration and, on x86_64, successful `test_kexec_jump` compilation. Runtime signals are kselftest pass/skip/fail statuses from the shell scripts depending on root privileges, kernel config, secure boot, and signature policy.
