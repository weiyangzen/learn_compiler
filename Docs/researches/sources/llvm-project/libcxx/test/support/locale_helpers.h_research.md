# Research: sources/llvm-project/libcxx/test/support/locale_helpers.h

## Purpose
Supplies locale-sensitive normalization helpers used by tests whose expected currency or punctuation output differs across platforms and C libraries.

## Important APIs/Data Structures
The `LocaleHelpers` namespace defines `convert_thousands_sep`, `negate_en_US`, separator fallback helpers, `currency_symbol_ru_RU`, and `currency_symbol_zh_CN`. Currency helpers return `MultiStringType`.

## Control Flow
Wide-string helpers scan formatted output to replace spaces used as thousands separators before the decimal part. Currency-symbol functions branch on glibc version, Windows, FreeBSD, AIX, and Apple availability checks.

## Dependencies
Depends on `<string>`, optional `<cwctype>`, `platform_support.h`, `test_macros.h`, and `make_string.h`.

## Integration Points
Used by locale, money, and formatting tests that must compare expected strings while tolerating implementation-defined locale database differences.

## Risks
Platform branches encode external locale-data behavior, so OS or libc updates can invalidate expected symbols. Wide-character branches are disabled when `TEST_HAS_NO_WIDE_CHARACTERS` is set.

## Test/Build Signals
Builds depend on platform feature macros. Runtime assertion failures in locale tests signal changed locale database behavior rather than necessarily a libc++ regression.
