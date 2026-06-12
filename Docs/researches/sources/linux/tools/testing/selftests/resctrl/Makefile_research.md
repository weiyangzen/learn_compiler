# Research: sources/linux/tools/testing/selftests/resctrl/Makefile

## Purpose
This file builds the resctrl_tests binary from the resctrl C sources and links it with pthread support through the kselftest lib.mk flow.

## Important APIs/Data Structures
- Local functions, macros, targets, or structures: `CFLAGS = -g -Wall -O2 -D_FORTIFY_SOURCE=2`, `CFLAGS += $(KHDR_INCLUDES)`, `TEST_GEN_PROGS := resctrl_tests`, `LOCAL_HDRS += $(wildcard *.h)`, `include ../lib.mk`, `CFLAGS += -I$(top_srcdir)/tools/include`.

## Control Flow
Defines kselftest targets and compiler/linker flags, then delegates common build/run/install behavior to the nearest kselftest lib.mk.

## Dependencies
- kselftest `../lib.mk`/`../../lib.mk` include flow when present.
- resctrl filesystem, sysfs CPU/cache metadata, perf events, and kselftest result APIs.

## Integration Points
- shared `resctrl.h` test descriptors and callbacks, `/sys/fs/resctrl`, `/sys/devices/system/cpu`, perf_event_open, and kselftest reporting.
- included by `make -C tools/testing/selftests` or subdirectory selftest builds through lib.mk.

## Risks
- shell parsing is sensitive to whitespace, quoting, privileges, and missing external commands.
- results are hardware- and topology-dependent; offline CPUs, SNC, noisy memory traffic, and unavailable PMUs can cause skips or false failures.

## Test/Build Signals
- CFLAGS = -g -Wall -O2 -D_FORTIFY_SOURCE=2.
- CFLAGS += $(KHDR_INCLUDES).
- TEST_GEN_PROGS := resctrl_tests.
- LOCAL_HDRS += $(wildcard *.h).
- include ../lib.mk.
- CFLAGS += -I$(top_srcdir)/tools/include.
