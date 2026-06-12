# Research: sources/linux/tools/testing/selftests/arm64/fp/rdvl-sme.c

## Purpose
Tiny helper executable that prints the current SME vector length in bytes. It is used when a parent test needs to observe vector length after `exec()`.

## Important APIs/Data Structures
Calls `rdvl_sme()` declared in `rdvl.h` and prints the returned integer to stdout.

## Control Flow
`main()` calls the assembly helper, prints the integer with a trailing newline, and exits 0.

## Dependencies
Depends on `rdvl.h` and the linked implementation in `rdvl.S`. Runtime requires SME instruction support if executed on a path where SME is expected.

## Integration Points
`vec-syscfg.c` runs `./rdvl-sme` through a pipe to verify child/default SME vector length behavior.

## Risks
It performs no feature probing itself; callers must skip or avoid it on systems without SME. Any stdout formatting change would break parsers expecting a single integer line.

## Test/Build Signals
Build is a normal C object linked with `rdvl.S`. Runtime signal is stdout containing the numeric VL and exit status 0.
