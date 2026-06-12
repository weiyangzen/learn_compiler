# Research: sources/llvm-project/libcxx/include/__ostream/basic_ostream.h

## Purpose
Implements `std::basic_ostream`, formatted and unformatted output operations, stream manipulators, and insertion overloads for strings, smart pointers, bitsets, and error codes when localization is enabled.

## Important APIs/data structures
The main type is `basic_ostream<CharT, Traits>` with nested `sentry`. Key APIs include numeric and pointer insertion operators, streambuf insertion, `put`, `write`, `flush`, `tellp`, `seekp`, manipulators `endl`, `ends`, `flush`, forwarding rvalue insertion, and overloads for character sequences, `basic_string`, `basic_string_view`, `shared_ptr`, `unique_ptr`, `bitset`, and deleted C++20 character overloads.

## Control flow
Formatted output constructs a `sentry`, uses locale `num_put` or padding helpers, and sets fail/bad bits on failure. The sentry flushes tied streams on construction and handles `unitbuf` flushing on destruction. Unformatted output writes through the stream buffer and maps failures to stream state. Exception-enabled builds catch and route failures through `__set_*bit_and_consider_rethrow`.

## Dependencies
It depends on localization facets, stream buffer iterators, padding/output helpers, `basic_ios`, streambuf, exception operations, `unique_ptr`, allocation exceptions, error_code, bitset, string view, and smart pointer forward declarations.

## Integration points
This header backs `<ostream>` and is used by iostream specializations, string and bitset output, error-code diagnostics, and smart pointer streaming.

## Risks
The whole implementation is gated by `_LIBCPP_HAS_LOCALIZATION`. Stream state transitions and exception masks must follow iostream rules. Character pointer overloads must avoid accepting deleted mixed-encoding cases in C++20. Temporary widening buffers must handle allocation failure and cleanup.

## Test/build signals
Tests should cover numeric formatting with locales, padding/alignment, streambuf insertion, sentry tie/unitbuf behavior, exception masks, unformatted writes, seek/tell failures, smart pointer and error_code insertion, deleted character overloads, and narrow/wide stream explicit instantiations.
