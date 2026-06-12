# Research: sources/linux/tools/testing/selftests/ir/Makefile

## Purpose

This Makefile builds and registers the infrared loopback selftest: the shell driver `ir_loopback.sh` and the compiled helper `ir_loopback`.

## Important APIs and Data Structures

- `TEST_PROGS := ir_loopback.sh` registers the executable test script.
- `TEST_GEN_PROGS_EXTENDED := ir_loopback` builds the helper binary without making it a standalone test entry.
- `APIDIR := ../../../include/uapi` supplies Linux UAPI include paths.
- `CFLAGS += -Wall -O2 -I$(APIDIR)` sets warning, optimization, and header options.

## Control Flow

Make declares the shell test and helper binary, appends C flags for Linux UAPI headers, then includes `../lib.mk` for shared kselftest rules.

## Dependencies

It depends on `ir_loopback.c`, `ir_loopback.sh`, Linux UAPI LIRC headers, a C compiler, and the kselftest `lib.mk`.

## Integration Points

The shell script loads/configures the loopback module and invokes the compiled helper. `lib.mk` handles build and install layout so both files are available when the IR selftest runs.

## Risks

Header availability is important because `ir_loopback.c` uses LIRC/rc protocol definitions and carries compatibility fallbacks only for some old constants. If `TEST_GEN_PROGS_EXTENDED` is not installed next to the script, the script cannot run.

## Test and Build Signals

Signals are successful compilation of `ir_loopback`, correct installation of `ir_loopback.sh` and helper, and runtime kselftest pass on systems with the `rc-loopback` module and LIRC devices.
