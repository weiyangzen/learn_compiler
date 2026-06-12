# Research: sources/llvm-project/libcxx/include/__locale_dir/messages.h

## Purpose

`messages.h` implements the standard `messages` and `messages_byname` locale facets for message catalog lookup.

## Important APIs and Data Structures

- `messages_base::catalog` is an `intptr_t` handle.
- `template<class _CharT> class messages` exposes `open`, `get`, and `close`, plus virtual `do_open`, `do_get`, and `do_close`.
- `_LIBCPP_HAS_CATOPEN` controls whether POSIX `catopen`, `catgets`, and `catclose` are used.
- `messages_byname` is a by-name facet wrapper with constructors for C strings and `string`.

## Control Flow

On supported Unix-like systems, `do_open` calls `catopen`, `do_get` converts the default message to UTF-8, calls `catgets`, widens the result back to `char_type`, and `do_close` calls `catclose`. Without `catopen`, open returns `-1`, get returns the default, and close is a no-op.

## Dependencies

The header depends on locale facet infrastructure, back insert iterators, strings, optional `<nl_types.h>`, and UTF conversion helpers from the locale implementation.

## Integration Points

It integrates with `std::locale` facet lookup and external POSIX message catalog systems where available. The by-name facet accepts names but delegates behavior to the base facet implementation.

## Risks

`catalog` must be large enough to hold `nl_catd`, guarded by a static assertion. UTF narrowing/widening can fail or produce unexpected results for unsupported encodings. Many platforms deliberately fall back to default messages.

## Test and Build Signals

Signals include builds with and without `_LIBCPP_HAS_CATOPEN`, message catalog lookup tests on POSIX systems, fallback tests on unsupported platforms, and wide-character message conversion tests.
