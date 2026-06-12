# Research: sources/llvm-project/libcxx/include/__locale_dir/wstring_convert.h

## Purpose

`wstring_convert.h` implements the deprecated `std::wstring_convert`, converting between byte strings and wide strings through a `codecvt` facet.

## Important APIs and Data Structures

- `wstring_convert<_Codecvt, _Elem, _WideAlloc, _ByteAlloc>` owns a `_Codecvt*`, a conversion state, conversion count, and optional byte/wide error strings.
- `byte_string` and `wide_string` aliases model the conversion endpoints.
- Public APIs include `from_bytes`, `to_bytes`, `converted`, and `state`, with constructors for owned codecvt, explicit state, error strings, and move construction.

## Control Flow

`from_bytes` allocates an initial wide buffer, repeatedly calls `codecvt::in`, grows on `partial`, appends directly on `noconv`, tracks consumed bytes, and returns the result on `ok`. `to_bytes` mirrors the process with `codecvt::out`, then repeatedly calls `unshift` to flush shift state before returning. On error, the configured error string is returned or a range error is thrown.

## Dependencies

The header depends on locale/codecvt definitions, allocators, `string`, address helpers, and range-error throwing helpers through libc++ support. It is gated to pre-C++26 or `_LIBCPP_ENABLE_CXX26_REMOVED_WSTRING_CONVERT`.

## Integration Points

It is a legacy conversion utility used by code that still depends on codecvt-based string conversions. It shares design concerns with `wbuffer_convert` but works on in-memory strings.

## Risks

The class owns the codecvt pointer and deletes it in the destructor. Conversion loops must detect no-progress conditions to avoid infinite loops. Buffer growth based on current output size can misbehave if a facet repeatedly returns partial without output progress. State handling uses a local copy during conversion rather than committing back.

## Test and Build Signals

Signals include byte-to-wide and wide-to-byte conversion tests, error-string and throwing behavior, `converted()` counts, move construction, `noconv` paths, unshift behavior, and C++26 removed-feature gating tests.
