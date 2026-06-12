# Research: sources/linux/tools/testing/selftests/lib/bitmap.sh

## Purpose
Runs the kernel module selftest for bitmap library behavior.

## Important APIs/Data Structures
Invokes `../kselftest/module.sh` with module category/name arguments `"bitmap"` and `test_bitmap`.

## Control Flow
The shell script resolves its directory and delegates all real test work to the generic kselftest module runner.

## Dependencies
Depends on `kselftest/module.sh` and an available `test_bitmap` kernel module.

## Integration Points
Registered as `TEST_PROGS` by `lib/Makefile`, so the common selftest runner executes it.

## Risks
All error handling is delegated. The script assumes it is run from a layout where `../kselftest/module.sh` exists relative to the script.

## Test/Build Signals
Success is the module runner exiting with status `0`; skip/failure semantics come from `module.sh`.
