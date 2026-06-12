# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.functions/format_to.pass.cpp

## Purpose
This positive test validates non-locale `std::format_to` overloads for narrow and wide format strings. It checks content and iterator advancement across several output iterator forms.

## Important APIs and data structures
The local `test` lambda formats each shared case into a pre-sized `std::basic_string`, a `std::list` via `std::back_inserter`, a `std::vector` via `std::back_inserter`, and a fixed array through `cpp20_output_iterator<CharT*>`. It compares ranges with `std::equal`, checks direct iterator equality to `out.end()`, and reconstructs strings from raw buffers to preserve embedded NULs.

## Control flow
`main` runs the partial shared `format_tests` suite for `char`, then optional char-to-wide and wide partial suites. Each shared case is exercised through all output destinations. The exception callback is empty because invalid compile-time format strings are tested by `format_to.verify.cpp`.

## Dependencies
The file includes `<format>`, standard container/iterator headers, and libc++ helpers `format_tests.h`, `string_literal.h`, `test_format_string.h`, and `test_iterators.h`. It is gated for C++20 format support and known availability/toolchain annotations.

## Integration points
This driver adapts the generic shared test matrix to the iterator-output API. It ensures `std::format_to` cooperates with contiguous iterators, back insert iterators, and a C++20 output iterator wrapper, making it a behavioral bridge between formatter logic and output iterator requirements.

## Risks
Partial mode limits exhaustive type and buffer testing compared with `format.pass.cpp`. The fixed 4096-code-unit buffer can require maintenance if shared expected outputs grow. Back-inserter cases verify content but not a meaningful returned iterator position.

## Test/build signals
Passing signals exact output parity between `format_to` and shared expected strings, correct returned iterator for direct string/raw-pointer-style destinations, and support for wide-character overloads when enabled.
