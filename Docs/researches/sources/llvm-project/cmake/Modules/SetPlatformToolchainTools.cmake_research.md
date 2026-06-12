# Research: sources/llvm-project/cmake/Modules/SetPlatformToolchainTools.cmake

## Purpose
This module adjusts CMake archive command templates for AIX so static archive creation, append, and finishing commands use the correct 32/64-bit mode.

## Important APIs/data structures
- Reads global property `ENABLED_LANGUAGES` into `languages`.
- Sets `CMAKE_<lang>_ARCHIVE_CREATE`, `CMAKE_<lang>_ARCHIVE_APPEND`, and `CMAKE_<lang>_ARCHIVE_FINISH` for each enabled language.
- Uses AIX tool flags `-X32_64` on `ar` and `ranlib`.

## Control flow
- Gets currently enabled languages.
- If `CMAKE_SYSTEM_NAME` matches `AIX`, iterates every enabled language and rewrites archive command templates.
- On non-AIX systems, the module has no effect beyond reading the languages property.

## Dependencies
- Depends on CMake's language-specific archive command variables.
- Depends on AIX `ar`/`ranlib` accepting `-X32_64`.

## Integration points
- Included early by compiler-rt and other LLVM build configurations before static libraries are generated.
- Ensures archive rules work for all enabled languages on AIX.

## Risks
- Must be included after languages are enabled; otherwise the language list may be incomplete.
- Overrides CMake defaults globally for the configured project.
- Future AIX tool behavior or CMake built-in support could make the custom templates redundant or conflicting.

## Test/build signals
- Configure signal: on AIX, language archive variables contain `-X32_64`.
- Build signal: static libraries archive successfully for all enabled languages on AIX.
