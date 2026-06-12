# Research: sources/linux/tools/testing/selftests/kmod/Makefile

## Purpose

This Makefile registers the `kmod.sh` shell stress test without building local binaries.

## Important APIs and Data Structures

- `all:` is empty so plain `make` does not run tests.
- `TEST_PROGS := kmod.sh` declares the script as the test program.
- `include ../lib.mk` imports shared selftest install/run rules.
- `clean:` is empty because there are no generated local artifacts.

## Control Flow

The default `all` target does nothing, `lib.mk` handles the script as a kselftest program, and `clean` intentionally has no work.

## Dependencies

It depends on `kmod.sh`, the kselftest `lib.mk`, and the kernel-side `test_kmod` module described by the local config file at runtime.

## Integration Points

Top-level kselftest uses this Makefile to install and run the kmod stress script. The script itself loads and drives the `test_kmod` kernel test module.

## Risks

Because no binary is built, runtime coverage depends entirely on the script and the kernel module being available. The empty `all` target is deliberate but can surprise callers expecting compilation.

## Test and Build Signals

Build/install signal is successful registration of `kmod.sh`. Runtime signal comes from the script's stress cases and skip handling when module/tool prerequisites are absent.
