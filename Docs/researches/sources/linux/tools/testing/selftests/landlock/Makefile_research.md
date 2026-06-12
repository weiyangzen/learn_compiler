# Research: sources/linux/tools/testing/selftests/landlock/Makefile

## Purpose

This Makefile defines how the Landlock selftests are built. It discovers all `*_test.c` files as generated test programs, adds the `fs_bench` benchmark binary, declares helper binaries that are built as extended test artifacts, and wires the directory into the shared kselftest build rules.

## Important APIs/Data Structures

- `CFLAGS += -Wall -O2 $(KHDR_INCLUDES)` enables warnings, optimization, and installed kernel header includes.
- `LOCAL_HDRS += $(wildcard *.h)` records local headers as dependencies for the kselftest build.
- `src_test := $(wildcard *_test.c)` discovers test sources.
- `TEST_GEN_PROGS := $(src_test:.c=)` converts discovered tests to generated executable names and then appends `fs_bench`.
- `TEST_GEN_PROGS_EXTENDED` lists helper binaries: `true`, `sandbox-and-launch`, `wait-pipe`, and `wait-pipe-sandbox`.
- Per-target `LDLIBS` and `LDFLAGS` attach `-lcap -lpthread` to main test programs and `-static` to extended helpers.
- `include ../lib.mk` imports common kselftest build logic.

## Control Flow

The file first sets compilation flags and header dependencies, then computes the generated program list from the local source filenames. It adds `fs_bench` even though it does not match the `*_test.c` pattern. It declares extended helper programs separately so they can be built and installed for tests without being treated as normal runnable test cases.

The Makefile applies link options before and after including `../lib.mk`. The duplicated target-specific assignments cover both bare target names and `$(OUTPUT)/`-prefixed targets created by the shared kselftest rules.

## Dependencies

The build depends on installed kernel headers through `KHDR_INCLUDES`, local Landlock headers, libcap for capability manipulation, pthreads for multithreaded tests, and the common kselftest `lib.mk`. The source comment notes that a first build may require `make -C ../../../.. headers_install`.

## Integration Points

This file is the entry point for building `tools/testing/selftests/landlock` under the broader Linux selftests tree. It controls which local binaries are part of `TEST_GEN_PROGS` versus `TEST_GEN_PROGS_EXTENDED`, which affects what gets run by default and what is only provided as support tooling for other tests.

## Risks

Wildcard discovery means any new `*_test.c` file is automatically included, which is convenient but can surprise maintainers if a helper source is named like a test. The repeated target-specific assignments are easy to update inconsistently. Static linking of extended helpers may fail in environments without static libc or compatible static dependencies.

## Test/Build Signals

Build failures will generally appear as missing kernel headers, missing libcap or pthread linkage, or static-link failures for extended helpers. A healthy build produces executables for every `*_test.c`, `fs_bench`, and the four extended helper programs, with the shared kselftest rules handling output-directory variants.
