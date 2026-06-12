# Research: sources/llvm-project/lldb/include/lldb/lldb-versioning.h

## Purpose
`lldb-versioning.h` implements compile-time version annotations for the LLDB C++ public API. It lets clients opt into checks for API major/minor compatibility and for APIs that are new or deprecated in specific minor versions.

## Important APIs/Data Structures
The file defines `LLDB_API_MAJOR_VERSION` and `LLDB_API_MINOR_VERSION`, opt-in macros such as `LLDB_API_CHECK_VERSIONING`, `LLDB_API_MAJOR_VERSION_WANTED`, and `LLDB_API_MINOR_VERSION_WANTED`, implementation attributes `LLDB_API_IMPL_DEPRECATED` and `LLDB_API_IMPL_TOONEW` on supported Apple/Clang builds, and generated marker macros `LLDB_API_NEW_IN_DOT_N` and `LLDB_API_DEPRECATED_IN_DOT_N` for minor versions 0 through 99.

## Control Flow
All logic is preprocessor flow. If version checking is requested on an unsupported compiler/platform, preprocessing emits `#error`. If the wanted major version differs, preprocessing also emits `#error`. For each minor version, macros expand either to an unavailable/deprecated attribute or to nothing.

## Dependencies
This header has no C++ include dependencies. It depends on compiler predefined macros such as `__APPLE__` and `__clang__`.

## Integration Points
Public API declarations can annotate members with `LLDB_API_NEW_IN_DOT_x` or `LLDB_API_DEPRECATED_IN_DOT_x`. Client code can opt in to fail early when using newer APIs than its target LLDB minor version.

## Risks
The mechanism is compiler-conditional and explicitly does not support Python API versioning. Generated macro ranges must be kept high enough for future minor versions. Incorrect annotation can either block valid clients or fail to warn about deprecated APIs.

## Test/Build Signals
Compile-time diagnostics are the intended signal: unavailable attributes for too-new APIs, deprecation warnings for deprecated APIs, and version mismatch errors. Public API builds on Apple/Clang validate the active path; other platforms validate that opt-in checks fail clearly unless support macros are supplied.
