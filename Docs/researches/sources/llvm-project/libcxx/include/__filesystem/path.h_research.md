# Research: sources/llvm-project/libcxx/include/__filesystem/path.h

## Purpose
This header implements `std::filesystem::path`, including source character detection/conversion, path mutation, native/generic string observers, decomposition, comparison, iteration hooks, streaming, and hashing integration.

## Important APIs/Data Structures
Key internals are `__can_convert_char`, `__is_pathable_*` traits, `_PathCVT`, platform `__path_string`/`__path_value`, and optional `_PathExport`. `path` stores `string_type __pn_`, exposes `value_type`, `preferred_separator`, `format`, constructors from pathable sources/iterator ranges, assignment, `operator/=`, `append`, `concat`, modifiers, observers, decomposition, lexical operations, iterators, stream operators, and `hash<filesystem::path>`.

## Control Flow
Construction and assignment convert supported sources into native storage. Append semantics differ by platform: POSIX absolute sources clear the existing path, while Windows handles root names and root directories specially. String observers either return native storage or convert between UTF encodings. Decomposition and lexical algorithms delegate to private/out-of-line helpers.

## Dependencies
It depends on algorithms for replacement, functional/hash support, iterator traits, `addressof`, pathability type traits, move, `string`, `string_view`, and optional localization/quoted I/O.

## Integration Points
All filesystem operations use `path`. `path_iterator.h` defines the nested iterator, `u8path.h` builds paths from UTF-8 sources, and `operations.h` consumes lexical APIs.

## Risks
Character conversion behavior varies by `_LIBCPP_WIN32API`, localization, wide-character, and `char8_t` support. Append/root-name rules are platform-sensitive. Private parsing helpers must remain consistent with iterator and decomposition APIs.

## Test/Build Signals
Tests should cover pathable source constraints, char/wchar/char8_t/UTF conversions, POSIX and Windows append semantics, decomposition, lexical normalization/relative/proximate, streaming quotes, hashing, comparisons, and iterator begin/end.
