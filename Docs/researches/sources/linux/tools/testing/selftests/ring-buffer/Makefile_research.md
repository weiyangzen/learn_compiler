# Research: sources/linux/tools/testing/selftests/ring-buffer/Makefile

## Purpose
This file builds the ring-buffer mmap selftest binary map_test with kselftest headers and no-as-needed linker behavior.

## Important APIs/Data Structures
- Local functions, macros, targets, or structures: `CFLAGS += -Wl,-no-as-needed -Wall`, `CFLAGS += $(KHDR_INCLUDES)`, `TEST_GEN_PROGS = map_test`, `include ../lib.mk`.

## Control Flow
Defines kselftest targets and compiler/linker flags, then delegates common build/run/install behavior to the nearest kselftest lib.mk.

## Dependencies
- kselftest `../lib.mk`/`../../lib.mk` include flow when present.
- tracefs, `linux/trace_mmap.h`, and user_events tracefs setup helpers.

## Integration Points
- tracefs per-CPU `trace_pipe_raw`, trace mmap UAPI, snapshot triggers, and kselftest fixtures.
- included by `make -C tools/testing/selftests` or subdirectory selftest builds through lib.mk.

## Risks
- shell parsing is sensitive to whitespace, quoting, privileges, and missing external commands.
- requires root and tracefs support; global tracefs state and snapshot triggers can conflict with other tracing users.

## Test/Build Signals
- CFLAGS += -Wl,-no-as-needed -Wall.
- CFLAGS += $(KHDR_INCLUDES).
- TEST_GEN_PROGS = map_test.
- include ../lib.mk.
- built as `map_test`; assertions in kselftest harness validate mmap metadata/data and snapshot exclusion.
