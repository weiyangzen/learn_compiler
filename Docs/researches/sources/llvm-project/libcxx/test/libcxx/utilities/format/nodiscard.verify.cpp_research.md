# Research: sources/llvm-project/libcxx/test/libcxx/utilities/format/nodiscard.verify.cpp

## Purpose

This verify test checks libc++'s conforming extension that selected `<format>` functions and context accessors are marked `[[nodiscard]]`. It intentionally discards return values and expects compiler warnings.

## Important APIs/Data Structures

The test covers `std::format`, `std::vformat`, `std::formatted_size`, `std::make_format_args`, and wide-character variants where available. It also checks `std::basic_format_args::get`, `std::basic_format_context::arg`, `locale`, and `out`, plus `std::basic_format_parse_context<char>::begin` and `end`.

`test_format_context_create` is used to construct a `basic_format_context` over a `std::back_insert_iterator<std::string>`.

## Control Flow

The single `test()` function consists of deliberately ignored calls annotated with `expected-warning`. Conditional compilation adds wide-character and localization cases based on test macros. No runtime behavior is required.

## Dependencies

The file includes `<format>`, `<string>`, `test_format_context.h`, and `test_macros.h`, and optionally `<locale>`. Lit directives require C++20 or later and mark the test XFAIL when floating-point `to_chars` availability is missing.

## Integration Points

The test integrates with libc++'s public `<format>` API and test support for constructing format contexts. It verifies both free functions and member functions that should discourage ignored results.

## Risks

The expected warning text is compiler-specific and assumes diagnostics phrase ignored nodiscard return values consistently. Configuration macros can hide wide or locale paths, so platform coverage varies. The XFAIL documents a dependency on floating-point `to_chars` availability that is not central to nodiscard behavior.

## Test/Build Signals

A passing verify run emits all expected nodiscard warnings and no unexpected diagnostics. Missing warnings indicate an API lost its `[[nodiscard]]` annotation or a signature path is not covered by the attribute.
