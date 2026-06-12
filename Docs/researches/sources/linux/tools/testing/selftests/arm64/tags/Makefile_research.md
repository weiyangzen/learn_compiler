# Research: sources/linux/tools/testing/selftests/arm64/tags/Makefile

## Purpose

`sources/linux/tools/testing/selftests/arm64/tags/Makefile` builds the arm64 tagged-address syscall smoke test.

## Important APIs and Data Structures

Important build variables and targets include:
- `CFLAGS += $(KHDR_INCLUDES)`
- `TEST_GEN_PROGS := tags_test`
- `include ../../lib.mk`

## Control Flow

Make evaluates included kernel selftest helper rules first, expands local program/object/documentation lists, then lets `lib.mk` or the included script makefiles provide the common compile, install, docs, and cleanup recipes.

## Dependencies

The file depends on the kernel selftest make infrastructure referenced by its `include` lines plus the local source/object names listed in its variables.

## Integration Points

It integrates with `make -C tools/testing/selftests/...` and with the top-level kselftest build by declaring generated programs, helper files, and local CFLAGS/LDLIBS.

## Risks

The risk is stale source discovery, missing generated-object dependencies, or host-tool/library assumptions that break cross-builds or partial selftest builds.

## Test and Build Signals

Build signals are successful `make` in this selftest directory, correct generated binary lists, and clean integration with `make kselftest` or targeted selftest invocations.
