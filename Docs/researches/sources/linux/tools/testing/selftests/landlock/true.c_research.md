# Research: sources/linux/tools/testing/selftests/landlock/true.c

## Purpose
Minimal helper program that exits successfully.

## Important APIs/Data Structures
Only defines `main(void)` and returns `0`.

## Control Flow
Execution enters `main` and immediately returns success.

## Dependencies
No runtime dependencies beyond the C runtime/startup environment.

## Integration Points
Useful as a harmless executable target for Landlock tests that need to launch a known-success process.

## Risks
No functional risk in the program itself; failures would indicate build, execution, or test harness issues.

## Test/Build Signals
Builds as a tiny C binary. Runtime signal is exit status `0`.
