# Research: sources/llvm-project/libcxx/include/__filesystem/u8path.h

## Purpose
This header defines deprecated-with-`char8_t` `std::filesystem::u8path` helpers for constructing paths from UTF-8 sources.

## Important APIs/Data Structures
It provides `u8path(InputIt, InputIt)`, a Windows/localization null-sentinel overload, and `u8path(Source const&)`. Static assertions require source character type `char` or, when enabled, `char8_t`.

## Control Flow
On POSIX-like targets, `u8path` directly constructs `path` from the source. On Windows it converts UTF-8 byte strings to `wstring` using `__widen_from_utf8` before constructing `path`. Source overload unwraps iterators and delegates to the range overload on Windows.

## Dependencies
It depends on iterator unwrapping, config, `path`, locale conversion helpers, and `string`.

## Integration Points
It bridges legacy UTF-8 path construction APIs with `path`'s native representation and conversion machinery.

## Risks
The function is deprecated when `char8_t` support exists. Windows conversion requires localization support for the primary overloads. Static assertions reject unsupported source character types.

## Test/Build Signals
Tests should cover char and char8_t sources, iterator and source overloads, Windows UTF-8-to-wide conversion, POSIX pass-through behavior, deprecation diagnostics, and rejected wchar/UTF-16 sources.
