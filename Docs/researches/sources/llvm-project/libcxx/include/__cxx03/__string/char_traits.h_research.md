# Research: sources/llvm-project/libcxx/include/__cxx03/__string/char_traits.h

## Purpose
Implements `std::char_traits` specializations and internal string search helpers for libc++ C++03 string and stream facilities.

## Important APIs/Data Structures
Declares the primary `char_traits` template and defines specializations for `char`, `wchar_t`, and conditionally `char8_t`, `char16_t`, and `char32_t`. It provides standard operations such as `assign`, `eq`, `lt`, `compare`, `length`, `find`, `move`, `copy`, `to_char_type`, `to_int_type`, `eq_int_type`, `eof`, and `not_eof`. It also defines internal helpers for substring find/rfind/find_first/find_last style operations and hash support for character pointer ranges.

## Control Flow
Character operations use constexpr-friendly libc++ C-function wrappers where possible and fall back to loops for nontrivial character types. Copy operations assert non-overlap, move allows overlap, and length/find scan until the sentinel. Search helpers implement reusable algorithms over trait equality and ordering for string member functions.

## Dependencies
Includes algorithms, assertions, hash/identity, iterator traits, `constexpr_c_functions.h`, constant-evaluation traits, pointer range utilities, Cstddef/Cstdint/Cstdio, and `iosfwd` for stream position types.

## Integration Points
This is a core dependency of `basic_string`, streams, locale, and hashing. The `state_type` and `pos_type` choices connect to `mbstate_t`, `streamoff`, `streampos`, and `fpos` from other libc++ headers.

## Risks
This header sits on a very broad ABI and behavioral surface. Overlap assertions, EOF conversions, signedness of `char`, constexpr behavior, and optimized C-function dispatch can all cause subtle regressions across string and stream code.

## Test/Build Signals
The build signal is huge: string, stream, constexpr, and locale tests. Focused tests should cover each specialization, constant-evaluated compare/length/find/copy/move, overlap diagnostics, EOF round trips, substring helpers, and hash consistency.
