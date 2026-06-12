# Research: sources/linux/tools/testing/selftests/tty/Makefile

## Purpose
This Makefile builds the TTY selftest binaries for timestamp update and TIOCSTI behavior.

## Important APIs and Data Structures
It sets `CFLAGS = -O2 -Wall`, lists `TEST_GEN_PROGS := tty_tstamp_update tty_tiocsti_test`, adds `LDLIBS += -lcap`, includes `../lib.mk`, and gives `tty_tiocsti_test` an explicit libcap link line.

## Control Flow
The inherited kselftest rules compile the two C sources and link against libcap where needed.

## Dependencies
It depends on a C compiler, kselftest `lib.mk`, and libcap development libraries for capability inspection and manipulation.

## Integration Points
It integrates the TTY tests into the selftests build and run framework.

## Risks
If libcap headers or library are missing, the TIOCSTI test build fails. The global `LDLIBS` also affects both test binaries.

## Test/Build Signals
Successful build produces `tty_tstamp_update` and `tty_tiocsti_test`. Link failures commonly indicate missing `-lcap` support.
