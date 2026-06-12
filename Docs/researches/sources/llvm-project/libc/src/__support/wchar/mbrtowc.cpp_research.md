# Research: sources/llvm-project/libc/src/__support/wchar/mbrtowc.cpp

## Purpose
Implements internal restartable conversion from a multibyte UTF-8 sequence to one wide character.

## Important APIs/Data Structures
Implements `internal::mbrtowc(wchar_t *pwc, const char *src_ptr, size_t max_src_bytes, mbstate *ps)`.

## Control Flow
The function validates existing state, returns zero for null source, pushes input bytes until a full character or byte limit, returns `EILSEQ` on invalid encoding, pops UTF-32 into `wchar_t`, returns zero for null character, returns consumed byte count for normal characters, and returns `-2` for incomplete but potentially valid sequences.

## Dependencies
Depends on errno, size/wchar types, common/error support, config macros, `CharacterConverter`, and `mbstate`.

## Integration Points
Backs public `mbrtowc` and string conversion helpers that need restartable state semantics.

## Risks
Correct return values are subtle, especially null source, null character, incomplete sequence, and preserved partial state. Assumes `wchar_t` can hold UTF-32 values.

## Test/Build Signals
Tests should cover ASCII, multibyte UTF-8, partial sequence across calls, invalid sequence, null source, null character, zero byte limit, and invalid initial state.
