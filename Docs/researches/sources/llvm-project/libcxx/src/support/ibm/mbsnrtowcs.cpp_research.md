# Research: sources/llvm-project/libcxx/src/support/ibm/mbsnrtowcs.cpp

## Purpose
Provides an IBM platform implementation of `mbsnrtowcs`, converting bounded multibyte input to wide characters.

## Important APIs/Data Structures
Exports `mbsnrtowcs(wchar_t*, const char**, size_t, size_t, mbstate_t*)`. It uses `mbrtowc`, `mbstate_t`, a temporary `wchar_t` buffer, and sentinel return values for terminated, invalid, and incomplete sequences.

## Control Flow
The loop converts one multibyte character at a time while source bytes and destination slots remain. Null destination ignores destination size. Limited destination space uses a temporary buffer and restores conversion state if the next character will not fit.

## Dependencies
Uses `<cstddef>`, `<cwchar>`, `<limits.h>`, and `<string.h>`.

## Integration Points
Fills a POSIX API gap for IBM/zOS support code used by libc++ locale and conversion layers.

## Risks
State rollback, source pointer update rules, null-destination behavior, and byte-count versus wide-character-count handling are subtle.

## Test/Build Signals
Signals include IBM builds and conversion tests for null destination, invalid/incomplete input, null terminators, limited buffers, and stateful encodings.
