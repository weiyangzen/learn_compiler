# Research: sources/gcc/libstdc++-v3/include/bits/stream_iterator.h

## Purpose
This header implements the standard stream iterators that adapt formatted stream extraction and insertion to the iterator model: `istream_iterator` for input and `ostream_iterator` for output.

## Important APIs/Data Structures
`istream_iterator<_Tp, _CharT, _Traits, _Dist>` stores three pieces of state: `_M_stream`, `_M_value`, and `_M_ok`. `_M_value` caches the last extracted object, and `_M_ok` tracks whether the iterator is still valid for dereference/increment.

`ostream_iterator<_Tp, _CharT, _Traits>` stores `_M_stream` and an optional delimiter pointer `_M_string`. Its assignment operator is the real output action; dereference and increment are no-op iterator syntax adapters returning `*this`.

The important private helper is `istream_iterator::_M_read()`, which performs `operator>>` extraction and flips the iterator into end state on failure.

## Control Flow
Constructing `istream_iterator` from a stream immediately calls `_M_read()`, so the iterator is primed with the first extracted value rather than deferring extraction until dereference.

`operator*` returns the cached `_M_value` and uses debug-mode checks to reject dereferencing an invalid iterator. `operator++` and `operator++(int)` also validate `_M_ok`, then call `_M_read()` to fetch the next token.

Equality for input iterators is not just a raw stream-pointer comparison. `_M_equal()` compares `_M_ok` first and only compares `_M_stream` when both iterators are still valid. The comment explains why: older code paths historically did not null out `_M_stream` at end-of-stream, so compatibility requires a separate status bit.

`ostream_iterator::operator=` writes the value with `operator<<` and then writes the delimiter if one was supplied. No buffering or retry logic exists in this layer; it simply forwards to the underlying stream.

## Dependencies
The file depends on `<iosfwd>` for stream declarations, `<bits/stl_iterator_base_types.h>` for iterator base machinery, `<bits/move.h>` for address helpers, and `<debug/debug.h>` for checked-iterator diagnostics.

Concept-enabled builds add `default_sentinel_t` interoperability for `istream_iterator`, which changes how end-of-range comparisons can be expressed in C++20-style code.

## Integration Points
This is the implementation body behind the stream iterator facilities exposed through the iterator-related public headers. Algorithms that consume input iterators can read formatted stream values through `istream_iterator`, and output algorithms can format values into streams through `ostream_iterator`.

The file assumes the element type supports the relevant stream operators. That is the main integration contract: extraction is delegated to `operator>>`, insertion to `operator<<`.

The debug hooks integrate these iterators into libstdc++'s checked-iterator diagnostics, producing better failure messages for invalid dereference or increment.

## Risks
`ostream_iterator` does not own the delimiter string. The constructor comment explicitly states the delimiter must outlive the iterator, so passing a dangling pointer is an immediate misuse risk.

`istream_iterator` caches extracted values. That is standard behavior, but it means dereference does not pull from the stream and repeated dereference reads the same cached object until increment happens.

End-state handling is subtle because of historical compatibility. The separate `_M_ok` flag exists precisely because stream-pointer-nullness alone is not sufficient for all compiled code combinations.

Formatted extraction and insertion can have side effects from locale, formatting flags, and user-defined operators. None of those behaviors are normalized here; this header simply forwards them through the iterator abstraction.

## Test/Build Signals
The file suppresses deprecation warnings around inheriting from `std::iterator`, which signals ongoing compatibility work with old iterator base patterns.

Tests should cover failed extraction, equality against end iterators and default sentinels, delimiter emission, repeated dereference before increment, and debug-mode misuse checks for invalid dereference and increment.
