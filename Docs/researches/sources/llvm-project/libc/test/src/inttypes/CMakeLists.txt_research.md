# Research: sources/llvm-project/libc/test/src/inttypes/CMakeLists.txt

## Purpose
Registers inttypes unit tests for integer absolute value, division, and strtoimax/strtoumax conversions.

## Important APIs/Data Structures
Uses add_custom_target(libc_inttypes_tests) and add_libc_test entries for strtoimax_test, strtoumax_test, imaxdiv_test, and imaxabs_test.

## Control Flow
CMake declares the suite, then attaches each test source with support headers and libc implementation dependencies.

## Dependencies
Depends on libc inttypes implementations, stdlib include support for division types, and stdlib StrtolTest support for conversion tests.

## Integration Points
Integrates inttypes tests into the libc test build as libc_inttypes_tests.

## Risks
The imaxabs entry lists ../stdlib/DivTest.h as HDRS despite testing imaxabs, which may be harmless but looks mechanically copied.

## Test/Build Signals
Build signal is four registered tests linked with their listed inttypes dependencies.
