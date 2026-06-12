# Research: sources/llvm-project/libc/src/__support/wchar/mbsnrtowcs.h

## Purpose
Implements internal bounded conversion from a multibyte string pointer to a wide-character string.

## Important APIs/Data Structures
`internal::mbsnrtowcs(wchar_t *dst, const char **src, size_t max_src_bytes, size_t max_dst_chars, mbstate *ps)` returns `ErrorOr<size_t>`.

## Control Flow
The function validates `src` and state, constructs a `StringConverter<char8_t>`, repeatedly pops UTF-32 characters, optionally writes them to `dst`, stops on null character with `*src = nullptr`, stops at conversion limits with `*src` advanced by consumed source index, and returns errors otherwise.

## Dependencies
Depends on errno, size/wchar types, common/error support, config/null-check macros, `CharacterConverter`, `mbstate`, and `StringConverter`.

## Integration Points
Backs public `mbsnrtowcs`-style APIs.

## Risks
Pointer update semantics differ when `dst` is null versus non-null. Handling of incomplete source at `max_src_bytes` depends on `StringConverter` returning sentinel `-1`.

## Test/Build Signals
Tests should cover null destination length calculation, destination limits, source byte limits, null terminator handling, invalid state, invalid UTF-8, and source pointer advancement.
