# Research: sources/llvm-project/libc/test/src/locale/localeconv_test.cpp

## Purpose
Checks default localeconv decimal-point behavior.

## Important APIs/Data Structures
Uses LIBC_NAMESPACE::localeconv, struct lconv, and EXPECT_STREQ.

## Control Flow
The single DefaultLocale test calls localeconv and expects decimal_point to equal a period.

## Dependencies
Depends on hdr/locale_macros.h, src/locale/localeconv.h, and UnitTest.

## Integration Points
Registered by locale/CMakeLists.txt as localeconv_test.

## Risks
Only decimal_point is checked; other lconv fields and locale switching interactions are not covered.

## Test/Build Signals
Runtime signal is localeconv returning a struct whose decimal_point string is '.'.
