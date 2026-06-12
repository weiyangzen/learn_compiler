# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/identifier-naming-standard-types.h

## Purpose
This header is a local fixture for identifier-naming Hungarian notation tests. It supplies standard integer, pointer, Windows-style, and C compatibility typedefs without depending on platform system headers.

## Important APIs/Data Structures
It defines aliases such as `int8_t`, `uint64_t`, `size_t`, `intptr_t`, `BYTE`, `WORD`, `DWORD`, `BOOL`, `BOOLEAN`, `FLOAT`, `HANDLE`, `FILE`, and many `INT`/`UINT` width variants. It also defines `NULL`, and in C mode defines `wchar_t`, `bool`, `true`, and `false`.

## Control Flow
There is no control flow. The header is purely declarative and uses preprocessor guards for `_MSC_VER` and `__cplusplus`.

## Dependencies
The header has no includes. It relies on compiler predefined `__WCHAR_TYPE__` for C `wchar_t` support.

## Integration Points
Hungarian notation tests include this file to give clang-tidy predictable canonical and typedef names. It lets tests exercise Windows-like prefixes on any host.

## Risks
Because these typedefs intentionally shadow common standard names, the header should remain confined to tests. Platform differences around `size_t`, `wchar_t`, or `_MSC_VER` can affect type canonicalization if changed.

## Test/Build Signals
The header is not run directly. Its signal comes from successful compilation and expected prefix fixes in the including identifier-naming tests.
