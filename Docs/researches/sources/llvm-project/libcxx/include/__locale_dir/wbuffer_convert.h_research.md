# Research: sources/llvm-project/libcxx/include/__locale_dir/wbuffer_convert.h

## Purpose

`wbuffer_convert.h` implements the deprecated `std::wbuffer_convert`, adapting a byte `streambuf` to a wide-character `basic_streambuf` through a `codecvt` facet.

## Important APIs and Data Structures

- `wbuffer_convert<_Codecvt, _Elem, _Tr>` derives from `basic_streambuf<_Elem, _Tr>`.
- It stores external and internal buffers, the wrapped byte streambuf, owned codecvt pointer, conversion state, current mode, ownership flags, and `always_noconv`.
- Public APIs include constructors, destructor, `rdbuf`, deleted copy operations, and `state`.
- Overridden streambuf hooks include `underflow`, `pbackfail`, `overflow`, `setbuf`, `seekoff`, `seekpos`, and `sync`.

## Control Flow

Reads enter read mode, preserve a small unget area, fetch bytes from the wrapped streambuf, and convert with `codecvt::in` unless `always_noconv` allows direct byte reuse. Writes enter write mode, convert pending internal characters with `codecvt::out`, handle partial conversions, and write external bytes to the wrapped buffer. `sync` flushes output including `unshift`, or backs up the underlying input position for unread converted data.

## Dependencies

The header depends on `basic_streambuf`, `char_traits`, `codecvt_base`, buffer algorithms, `ios_base` modes, and C string memory operations. It is only available before C++26 unless the removed facility is explicitly re-enabled.

## Integration Points

It supports legacy code that wraps byte streams for wide-character I/O using codecvt facets. It is paired conceptually with `wstring_convert`.

## Risks

The class owns the codecvt pointer and conditionally owns buffers, so destructor and `setbuf` ownership paths are sensitive. Partial conversions, variable-width encodings, seek rollback, and `always_noconv` pointer casts are complex. The fixed local one-character fallback in underflow/overflow requires careful reset.

## Test and Build Signals

Signals include deprecated facility builds for pre-C++26 or opt-in modes, read/write conversion tests, pback tests, partial conversion tests, seek/sync behavior, ownership/leak checks, and `always_noconv` paths.
