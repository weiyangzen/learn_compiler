# Research: sources/gcc/libstdc++-v3/include/ext/enc_filebuf.h

## Purpose
This header defines `enc_filebuf`, a `basic_filebuf` specialization that uses `encoding_state`-based traits so file I/O can carry extended encoding-conversion state through the stream buffer.

## Important APIs/Data Structures
- `enc_filebuf<_CharT>`: derives from `std::basic_filebuf<_CharT, encoding_char_traits<_CharT>>`.
- `traits_type`, `state_type`, and `pos_type`: tied to `encoding_char_traits`.
- Constructor `enc_filebuf(state_type& __state)`: seeds the inherited filebuf's starting conversion state.

## Control Flow
- Construction invokes the base `basic_filebuf` default constructor and then assigns `this->_M_state_beg = __state`.
- There is no additional runtime logic in this header; it relies on base `basic_filebuf` machinery plus the `codecvt`/traits setup from `codecvt_specializations.h`.

## Dependencies
- `<fstream>` and `<locale>`.
- `<ext/codecvt_specializations.h>` for `encoding_state` and `encoding_char_traits`.
- Internal concept check macro `__glibcxx_class_requires`.

## Integration Points
- Meant for encoded file I/O scenarios where `std::basic_filebuf` needs a richer state type than `mbstate_t`.
- Ties directly into the `codecvt<_InternT, _ExternT, encoding_state>` specialization defined in the companion header.

## Risks
- This header assumes access to protected filebuf state internals such as `_M_state_beg`, so it is tightly coupled to libstdc++ implementation details.
- It only establishes initial state; correctness of actual conversion depends on locale facet configuration and `encoding_state` validity.

## Test/Build Signals
- Hosted-only extension.
- The clearest signal is successful encoded round-trip file I/O using a locale configured with the matching `codecvt` specialization.
- Build compatibility depends on the inherited `basic_filebuf` layout still exposing `_M_state_beg` as expected.
