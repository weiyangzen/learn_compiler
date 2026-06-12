# Research: sources/gcc/libstdc++-v3/include/bits/quoted_string.h

## Purpose
This header implements the machinery behind the `std::quoted` stream manipulator. It packages strings, string views, and C strings together with delimiter and escape characters, then provides insertion and extraction helpers that honor quoting and escaping rules.

## Important APIs/Data Structures
- `__detail::_Quoted_string<_String, _CharT>` is the core wrapper type. It stores the adapted string-like object plus delimiter and escape characters.
- The primary template requires `_String` to be a reference or pointer, matching the typical manipulator usage for mutable strings and C strings.
- A C++17 specialization supports `basic_string_view`, enabling insertion of non-owning views.
- Friend `operator<<` overloads handle:
- C-string insertion via `_Quoted_string<const _CharT*, _CharT>`,
- generic string/range insertion via `_Quoted_string<_String, _CharT>`.
- Friend `operator>>` handles extraction into `basic_string<...>&`.
- Inserters use a temporary `basic_ostringstream` to build the fully escaped quoted representation before sending it to the destination stream.

## Control Flow
- Insertion starts by placing the opening delimiter into the temporary output string.
- The implementation then iterates the source characters. Any occurrence of the delimiter or escape character is prefixed with the escape character before the character itself is appended.
- The closing delimiter is appended, and the finished temporary string is inserted into the target stream in one shot. This avoids ambiguous interaction with field width and padding rules.
- Extraction first reads one character. If it is not the configured delimiter, the code `unget()`s it and falls back to ordinary formatted string extraction.
- If the opening delimiter is present, the destination string is cleared, `skipws` is disabled temporarily, and characters are consumed until an unescaped closing delimiter is seen or stream failure occurs.
- Encountering the escape character causes the next character to be read literally and appended.

## Dependencies
- `<sstream>` provides `basic_ostringstream`, which the inserters use to stage the fully quoted text.
- The implementation depends on standard stream insertion/extraction, `ios_base` flags, and string/string_view facilities already available in the surrounding headers.
- The file requires C++11 and adds `string_view` support only in C++17-and-later builds.

## Integration Points
- This is the internal implementation for the public `<iomanip>` `std::quoted` manipulator.
- The inserters and extractor rely on ordinary `basic_ostream`/`basic_istream` semantics, so they compose with user stream state such as width and locale while carefully controlling whitespace skipping during quoted extraction.
- The use of a temporary string buffer specifically addresses the library defect about interaction with padding.

## Risks
- Extraction temporarily changes the stream’s `skipws` flag and then restores it. Any future early-return path must preserve that restoration logic.
- Falling back to ordinary extraction when the first character is not a delimiter is convenient but means quoted and unquoted parsing are intentionally mixed.
- The temporary `ostringstream` insertion strategy is simple and standards-compliant, but it can add allocation overhead for large quoted strings.

## Test/Build Signals
- The header is enabled only in C++11-and-later modes, with extra `string_view` coverage in C++17-and-later builds.
- Regression tests should cover embedded delimiters and escapes, width/padding behavior through the staging buffer, fallback extraction when the delimiter is absent, and whitespace handling inside quoted input.
- The embedded defect reference for DR 2344 is a strong signal that quoting versus padding semantics are a key conformance point.
