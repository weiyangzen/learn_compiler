# Research: sources/gcc/libstdc++-v3/src/c++98/istream.cc

## Purpose
This file implements core `basic_istream` character-sequence helpers for raw buffers and ignore/getline behavior, with optimized block reads from the underlying stream buffer.

## Important APIs/Data Structures
- `basic_istream<char>::getline(char_type*, streamsize, char_type)`
- `basic_istream<char>::ignore(streamsize, int_type)`
- `__istream_extract(istream&, char*, streamsize)`
- Wide-character equivalents under `_GLIBCXX_USE_WCHAR_T`
- `basic_istream::sentry`, `traits_type`, `__streambuf_type`, and locale `ctype`

## Control Flow
Representative flow patterns:
1. Reset `_M_gcount`.
2. Build a sentry and exit early if it fails.
3. Use `sgetc`, `snextc`, `egptr`, and `gptr` to consume buffered data efficiently.
4. Prefer bulk copying/scanning (`traits_type::find`, `ctype::scan_is`) when buffer spans are larger than one character.
5. Update `eofbit`, `failbit`, and `badbit` carefully, including edge cases for maximal `ignore`.
6. Null-terminate extracted C strings and reset width after raw extraction.

## Dependencies
- `<istream>`
- Locale facets via `use_facet<ctype<...>>`
- Exception handling support for forced unwind and generic failures

## Integration Points
- Backing implementation for common iostream operations used directly by user code.
- Interacts closely with streambuf internals and locale classification logic.

## Risks
- Very stateful code: off-by-one errors in `_M_gcount`, delimiter consumption, or null termination would be user-visible.
- `ignore` contains special handling for non-matchable delimiters and streamsize overflow edge cases.
- Exception-to-state translation must remain correct under unwinding.

## Test/Build Signals
- Key validations: correct `gcount`, delimiter consumption, `ignore(n, delim)` semantics, width-limited buffer extraction, EOF/fail transitions, and parity between char and wchar_t implementations.
