# Research: sources/gcc/libstdc++-v3/testsuite/std/format/context.cc

## Purpose
Validates the interface and non-copyable object model of `std::basic_format_context` and its aliases.

## Important APIs/Data Structures
The local concept `format_context_reqs` checks `Context::iterator`, `Context::char_type`, `Context::formatter_type<int>`, and the member functions `locale()`, `out()`, `advance_to()`, and `arg()`.

## Control Flow
The templated `check` function performs several `static_assert`s for a given `basic_format_context<Out, CharT>`, and the file instantiates it for `std::format_context`, `std::wformat_context`, and a raw `char*` output context.

## Dependencies
It only includes `<format>`.

## Integration Points
This is a type-interface conformance test for the context object passed through every formatter specialization.

## Risks
The file is sensitive to exact signature and special-member definitions, so even benign refactors of the context type can fail it if they alter exposed traits.

## Test/Build Signals
Compile success with all concept and type-equality assertions satisfied is the whole signal.
