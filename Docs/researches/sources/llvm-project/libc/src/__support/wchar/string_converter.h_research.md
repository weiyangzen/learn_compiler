# Research: sources/llvm-project/libc/src/__support/wchar/string_converter.h

## Purpose
Provides a generic stateful string converter that feeds a `CharacterConverter` from a source string and pops converted units into a destination budget.

## Important APIs/Data Structures
`StringConverter<T>` stores a `CharacterConverter`, source pointer/length/index, and remaining write count. Important methods are `pushFullCharacter()`, templated `pop<CharType>()`, and `getSourceIndex()`.

## Control Flow
`pop()` refuses when destination capacity is exhausted. If the converter needs a new full character, it pushes source elements until full, source-limited, or error. It rejects outputs that need more destination slots than remain, pops the requested character type, treats null output as source termination, decrements write budget, and returns the converted unit or error sentinel.

## Dependencies
Depends on char types, type traits, common/error wrappers, `CharacterConverter`, and `mbstate`.

## Integration Points
Used by `mbsnrtowcs` for UTF-8 to UTF-32 and `wcsnrtombs` for UTF-32 to UTF-8.

## Risks
The sentinel error `-1` is used for both limits and incomplete conversions, so callers must interpret it carefully. Clearing state when destination space is insufficient can discard a pending conversion.

## Test/Build Signals
Tests should cover destination exhaustion, source exhaustion mid-character, null terminator behavior, source index advancement, multi-byte output sizing, and invalid input propagation.
