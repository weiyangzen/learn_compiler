# Research: sources/llvm-project/libcxx/test/support/platform_support.h

## Purpose
Centralizes platform-specific test assumptions for locale names, temporary-file creation, and glibc version checks.

## Important APIs/Data Structures
Defines locale-name macros such as `LOCALE_en_US_UTF_8`, `LOCALE_fr_CA_ISO8859_1`, and `LOCALE_zh_CN_UTF_8`. It provides `get_temp_file_name()` and, on glibc, `glibc_version_less_than`.

## Control Flow
Temporary-file creation uses `_mktemp_s` and `_open` on Windows, a fallback random `/tmp` name when `unistd.h` is absent, or `mkstemp` otherwise. glibc comparison reads `_CS_GNU_LIBC_VERSION` and uses `strverscmp`.

## Dependencies
Depends on `test_macros.h`, C file APIs, `<string>`, and platform headers such as `<io.h>`, `<fcntl.h>`, `<sys/stat.h>`, or `<unistd.h>`.

## Integration Points
Locale tests and filesystem-like tests include this file for portable names and scratch files.

## Risks
The no-`unistd.h` fallback cannot guarantee uniqueness beyond the attempted file creation. Locale names depend on installed platform locale data.

## Test/Build Signals
Runtime aborts from temporary-file creation are strong environment signals. Locale failures may indicate missing locales rather than library regressions.
