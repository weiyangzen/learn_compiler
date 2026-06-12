# Research: sources/linux/tools/testing/selftests/coredump/stackdump

## Purpose
Acts as the core_pattern pipe helper that records stack pointer fields for all tasks of a crashing process.

## Important APIs/Data Structures
Consumes CRASH_PROGRAM_ID and STACKDUMP_FILE arguments, uses mktemp, iterates /proc/<pid>/task/*, reads /proc/<tid>/stat, extracts awk field 29, and atomically moves the temporary file into place.

## Control Flow
The script creates a temporary file, appends one stack value per task, then mv's the complete output to the requested destination.

## Dependencies
Requires sh, mktemp, basename, cat, awk, mv, and procfs task/stat visibility for the crashing process.

## Integration Points
Installed as a TEST_FILE by the coredump Makefile and invoked by stackdump_test.c through a pipe-style core_pattern command.

## Risks
It assumes /proc/<tid>/stat field numbering is stable and readable while the kernel is invoking the coredump helper. It has no explicit error handling for partial task iteration.

## Test/Build Signals
The consumer test expects STACKDUMP_FILE to exist and contain exactly one nonzero value per crashing process thread.
