# Research: sources/llvm-project/libc/test/src/locale/locale_test.cpp

## Purpose
Tests creation, activation, freeing, and validation behavior for libc locale_t handles.

## Important APIs/Data Structures
Uses newlocale, uselocale, freelocale, LC_ALL_MASK, LC_CTYPE_MASK, LC_NUMERIC_MASK, locale_t, and UnitTest expectations.

## Control Flow
DefaultLocale creates a C locale, installs it, frees it, then restores the old locale. NewLocaleValidation checks valid category masks, empty locale name defaulting to C, invalid masks, and invalid locale names.

## Dependencies
Depends on hdr/locale_macros.h and libc locale new/use/free functions.

## Integration Points
Registered by locale/CMakeLists.txt as locale_test.

## Risks
The test does not inspect category-specific behavior after switching. Freeing new_locale before restoring old_locale assumes uselocale returns a separate valid previous handle.

## Test/Build Signals
Runtime signal is non-null handles for valid C/empty locale requests and null handles for invalid mask/name requests.
