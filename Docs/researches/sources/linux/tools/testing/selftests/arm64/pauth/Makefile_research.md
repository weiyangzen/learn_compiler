# Research: sources/linux/tools/testing/selftests/arm64/pauth/Makefile

## Purpose

`sources/linux/tools/testing/selftests/arm64/pauth/Makefile` builds the arm64 pointer-authentication selftests, their shared helper object, and the separate exec target used by runtime tests.

## Important APIs and Data Structures

Important build variables and targets include:
- `CC := $(CROSS_COMPILE)gcc`
- `CFLAGS += -mbranch-protection=pac-ret`
- `pauth_cc_support := 1`
- `pauth_cc_support := $(shell if ($(CC) $(CFLAGS) -march=armv8.3-a -E -x c /dev/null -o /dev/null 2>&1) then echo "1"; fi)`
- `TEST_GEN_PROGS := pac`
- `TEST_GEN_FILES := pac_corruptor.o helper.o`
- `TEST_GEN_PROGS_EXTENDED := exec_target`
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
