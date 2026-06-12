# Research: sources/llvm-project/libc/test/src/locale/CMakeLists.txt

## Purpose
Registers locale and localeconv tests for the libc locale suite.

## Important APIs/Data Structures
Uses add_custom_target(libc-locale-tests) and add_libc_test for locale_test and localeconv_test.

## Control Flow
CMake creates the suite and declares two tests with dependencies on locale macros and the newlocale/uselocale/freelocale or localeconv implementations.

## Dependencies
Depends on hdr.locale_macros and the listed locale implementation targets.

## Integration Points
Integrates basic C locale behavior into libc-locale-tests.

## Risks
The suite covers only the C/default locale paths visible in the two test files, not full locale database behavior.

## Test/Build Signals
Build signal is two linked locale tests under libc-locale-tests.
