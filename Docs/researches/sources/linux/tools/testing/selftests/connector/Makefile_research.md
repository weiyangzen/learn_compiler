# Research: sources/linux/tools/testing/selftests/connector/Makefile

## Purpose
This Makefile builds the connector selftest program for proc connector filtering.

## Important APIs/Data Structures
It appends `-Wall $(KHDR_INCLUDES)` to `CFLAGS`, sets `TEST_GEN_PROGS = proc_filter`, and includes `../lib.mk`.

## Control Flow
There is no custom build flow beyond variable assignment. The shared kselftest `lib.mk` supplies the program build and install behavior.

## Dependencies
It depends on kernel UAPI headers for connector/proc connector definitions and the kselftest make infrastructure.

## Integration Points
The generated `proc_filter` binary exercises Linux connector netlink APIs and is the only target in this directory.

## Risks
Warnings are enabled with `-Wall`, so header or code changes can expose build issues. Missing kernel headers for proc connector filtering will break compilation.

## Test/Build Signals
Successful build produces `proc_filter`. Compile failures usually indicate unavailable UAPI definitions or include path problems.
