# Research: sources/linux/tools/testing/selftests/futex/Makefile

## Purpose
Top-level futex selftest makefile that delegates build, install, and clean operations to the `functional` subdirectory.

## Important APIs/Data Structures
Declares `SUBDIRS := functional` and `TEST_PROGS := run.sh`, with custom `all`, `INSTALL_RULE`, and `CLEAN` blocks.

## Control Flow
For each subdir, creates an output subdirectory, invokes make with `OUTPUT`, and copies subdir runner scripts when present.

## Dependencies
Depends on kselftest `../lib.mk`, `rsync`, and the functional makefile.

## Integration Points
Aggregates futex functional tests into the kselftest hierarchy.

## Risks
The copy condition checks `$$DIR/$(TEST_PROGS)`, tying subdir runner naming to the top-level value.

## Test/Build Signals
Successful build populates `$(OUTPUT)/functional` with compiled futex tests and runner scripts.
