# Research: sources/linux/lib/crc/tests/Makefile

## Purpose
Builds the CRC KUnit test object when CRC KUnit testing is enabled.

## Important APIs/Data Structures
- Maps `CONFIG_CRC_KUNIT_TEST` to `crc_kunit.o`.

## Control Flow
Kbuild includes this subdirectory unconditionally from the parent CRC Makefile, but this Makefile contributes an object only when the test symbol is enabled.

## Dependencies
Depends on Kbuild, `CONFIG_CRC_KUNIT_TEST`, and the test implementation in `crc_kunit.c`.

## Integration Points
Connects CRC Kconfig test selection to the KUnit test suite object.

## Risks
If the parent directory enters tests but this symbol is unset, no tests build, which is intentional but can be mistaken for coverage. Missing dependencies in Kconfig would surface here as unresolved symbols from the test object.

## Test/Build Signals
Build signal is `crc_kunit.o` appearing when `CONFIG_CRC_KUNIT_TEST=y/m`. Runtime signal is the CRC KUnit suite registering and executing.
