# Research: sources/linux/tools/testing/selftests/verification/Makefile

## Purpose
Registers verification selftest data files with kselftest rather than building a binary.

## Important APIs/Data Structures
Sets an empty `all` target, includes `../lib.mk`, and declares `TEST_FILES := test.d settings`.

## Control Flow
The selftests framework stages the listed files for the verification suite. No compile rule is defined here.

## Dependencies
Depends on selftests `lib.mk` and the presence of the referenced data files in the directory.

## Integration Points
Integrates verification test assets into the broader kselftest install/run flow.

## Risks
Because no executable is built here, missing or malformed data files surface only when the suite runner consumes them.

## Test/Build Signals
Build/install signal is successful staging of `test.d` and `settings`; no local compile output is expected.
