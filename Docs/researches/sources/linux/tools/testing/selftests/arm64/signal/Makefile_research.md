# Research: sources/linux/tools/testing/selftests/arm64/signal/Makefile

## Purpose

`sources/linux/tools/testing/selftests/arm64/signal/Makefile` discovers and builds arm64 signal selftest binaries from shared harness sources and individual testcase objects.

## Important APIs and Data Structures

Important build variables and targets include:
- `CFLAGS += -std=gnu99 -I.`
- `SRCS := $(filter-out testcases/testcases.c,$(wildcard testcases/*.c))`
- `PROGS := $(patsubst %.c,%,$(SRCS))`
- `TEST_GEN_PROGS := $(notdir $(PROGS))`
- `include ../../lib.mk`
- `COMMON_SOURCES := test_signals.c test_signals_utils.c testcases/testcases.c \`
- `COMMON_HEADERS := test_signals.h test_signals_utils.h testcases/testcases.h`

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
