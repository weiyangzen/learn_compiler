# Research: sources/gcc/libstdc++-v3/src/c++98/istream-string.cc

## Purpose
This file implements `istream` extraction into `std::basic_string` and `getline` overloads operating on strings, with ABI selection controlled by the including TU.

## Important APIs/Data Structures
- `operator>>(basic_istream<char>&, basic_string<char>&)`
- `getline(basic_istream<char>&, basic_string<char>&, char)`
- Optional `wchar_t` `getline` overloads
- `basic_istream::sentry`
- `use_facet<ctype<...>>`, `streambuf` getters like `sgetc`, `snextc`, `egptr`, `gptr`, `sbumpc`

## Control Flow
For formatted extraction:
1. Construct a sentry.
2. Clear the target string.
3. Respect stream width if set.
4. Use the locale `ctype` facet to stop at whitespace.
5. Prefer block copies from the streambuf when multiple characters are available.
6. Set `eofbit`/`failbit`/`badbit` as appropriate and reset width to zero.

For `getline`:
1. Construct a sentry in unformatted mode.
2. Clear the target string.
3. Pull characters until delimiter, EOF, or `max_size()`.
4. Consume the delimiter when found.
5. Set stream state bits consistently, including fail-on-empty extraction.

## Dependencies
- `<istream>`
- `<string>`
- Exception support via forced-unwind catches and `_M_setstate`

## Integration Points
- Supplies the string-based extraction surface used by user code and by the old-ABI wrapper `cow-istream-string.cc`.
- Depends on locale facets and streambuf internals rather than higher-level extraction loops.

## Risks
- State-bit correctness is subtle and explicitly tied to historical defect resolutions noted in comments.
- String growth depends on repeated appends from the streambuf; performance and exception safety both matter.
- Behavior differs by ABI depending on whether compiled directly or via the COW wrapper.

## Test/Build Signals
- Important coverage includes whitespace-delimited extraction, width-limited extraction, delimiter handling, EOF-at-start behavior, and exception-to-`badbit` conversion.
