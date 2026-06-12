# Research: sources/llvm-project/libc/src/__support/wchar/mbstate.h

## Purpose
Defines libc's internal restartable multibyte conversion state.

## Important APIs/Data Structures
`internal::mbstate` stores `char32_t partial`, `uint8_t bytes_stored`, and `uint8_t total_bytes`.

## Control Flow
The struct is passive state. `CharacterConverter` mutates it while pushing and popping UTF-8/UTF-32 conversion data.

## Dependencies
Depends on stdint proxy, `char32_t`, and common support.

## Integration Points
Used by all wchar conversion helpers in this subset.

## Risks
The representation assumes UTF-8/UTF-32 conversion and a maximum of four UTF-8 bytes. Public `mbstate_t` compatibility depends on wrapper code outside this file.

## Test/Build Signals
State transition tests should be driven through `CharacterConverter`, `mbrtowc`, `wcrtomb`, and string conversion APIs.
