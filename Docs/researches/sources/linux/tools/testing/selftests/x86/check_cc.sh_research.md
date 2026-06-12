# Research: sources/linux/tools/testing/selftests/x86/check_cc.sh

## Purpose
This shell helper probes whether a compiler can build a specific test program with optional flags.

## Important APIs/Data Structures
Inputs are positional: compiler command, test source path, then extra compiler flags. Output is exactly `1` for successful compilation and `0` otherwise.

## Control Flow
The script shifts off the compiler and source arguments, invokes the compiler with `-o /dev/null`, `-O0`, and remaining flags while suppressing stderr, prints the boolean result, and exits zero.

## Dependencies
It depends on a shell, the requested compiler, and the probe source file passed by the Makefile.

## Integration Points
The x86 Makefile uses it to populate `CAN_BUILD_I386`, `CAN_BUILD_X86_64`, and `CAN_BUILD_WITH_NOPIE`.

## Risks
The script reports only a binary capability and hides compiler diagnostics, so debugging failed probes requires rerunning the compiler manually.

## Test/Build Signals
`1` enables corresponding Makefile targets; `0` disables them or triggers warning paths.
