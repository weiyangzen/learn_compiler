# Research: sources/linux/tools/testing/selftests/mseal_system_mappings/Makefile

## Purpose
This Makefile builds the `sysmap_is_sealed` selftest for mseal system mappings.

## Important APIs/Data Structures
- Adds `-std=c99 -pthread -Wall $(KHDR_INCLUDES)` to CFLAGS.
- Declares `TEST_GEN_PROGS := sysmap_is_sealed`.
- Includes `../lib.mk`.

## Control Flow
- Standard kselftest rules compile the single generated test program.

## Dependencies
- Requires a C99 compiler, pthread support, and kernel header includes.
- Runtime behavior is in `sysmap_is_sealed.c`, which is outside this work item's allowed file set.

## Integration Points
- Registers the mseal system mappings binary with kselftest generated programs.

## Risks
- This Makefile alone does not express runtime prerequisites; they must be inferred from the C test at execution time.
- Header compatibility affects build if mseal-related definitions are required by the test source.

## Test/Build Signals
- Successful build emits `sysmap_is_sealed`.
- Runtime pass/fail is produced by that binary.
