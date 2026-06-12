# Research: sources/llvm-project/libcxx/test/std/ranges/range.adaptors/range.split/ctor.range.pass.cpp

## Purpose

This file covers construction from range and pattern arguments through `views::all` wrapping for the libc++ split ranges adaptor. It belongs to the scoped libc++ ranges adaptor test subset and should be read as a conformance test for `std::ranges::split_view` and `std::views::split`, not as production implementation code. Source synopsis/comments call out: `UNSUPPORTED: c++03, c++11, c++14, c++17` `template <input_range Range>` `constexpr split_view(Range&& r, range_value_t<Range> e); // explicit since C++23` `Make sure the arguments are moved, not copied.`.

## Important APIs/Data Structures

- Primary standard surface: `std::ranges::split_view` and `std::views::split`; this file specifically exercises the named constructor, adaptor, or conformance surface.
- Referenced standard ranges APIs include `std::ranges::begin`, `std::ranges::end`, `std::ranges::equal`, `std::ranges::forward_range`, `std::ranges::owning_view`, `std::ranges::random_access_range`, `std::ranges::range`, `std::ranges::range_value_t`, `std::ranges::ref_view`, `std::ranges::single_view`.
- Notable declarations in the file: `struct Counting {`; `struct ElementWithCounting : Counting {`; `using Counting::Counting;`; `constexpr bool operator==(const ElementWithCounting&) const { return true; }`; `struct RangeWithCounting : Counting {`; `constexpr bool operator==(const RangeWithCounting&) const { return true; }`; `struct StrView : std::ranges::view_base {`; `template <std::ranges::range R>`.

## Control Flow

A `constexpr` test function builds representative base ranges, constructs the adaptor under test, and checks behavior with compile-time-friendly assertions. `main` runs the same logic through `static_assert`, so the behavior must be valid during constant evaluation when the inputs permit it. Runtime `assert` calls verify observable iterator positions, dereferenced values, equality, sizes, or produced subranges. Additional `static_assert` checks validate concepts, overload availability, associated types, and `noexcept` or constraint behavior. The test also exercises adaptor-object call syntax or pipe syntax, so failures can come from closure object plumbing as well as the view type itself.

## Dependencies

- Standard/library headers: `algorithm`, `cassert`, `ranges`, `string`, `string_view`, `type_traits`, `utility`.
- Local libc++ test support headers: `test_convertible.h`, `test_macros.h`. Dependencies outside this work item are noted only as included helpers, not researched separately.

## Integration Points

The file integrates with libc++ ranges adaptor tests for split view. It validates `<ranges>` behavior through public constructors, adaptor objects, iterators, sentinels, and helper ranges from the libc++ test support layer. The report path mirrors the source path so higher-level research indexes can map this exact test back to its source file.

## Risks

Split view is sensitive to delimiter search state, empty-field production, common versus non-common sentinels, and iterator equality at the end of the final subrange. Constructor constraints and `views::all` wrapping are common regression points. Const-qualified overload behavior is part of the regression surface. The test should not be simplified to only happy-path iteration because many failures are constraint, overload, or associated-type regressions rather than obvious wrong output.

## Test/Build Signals

- Standard mode signal: this split test is intended for C++20 or later; explicit lit annotations are `UNSUPPORTED: c++03, c++11, c++14, c++17`.
- Assertion mix: 10 compile-time assertion(s), 12 runtime assertion(s), and 0 explicit same-type/concept identity check(s) were detected.
- The file is a `.pass.cpp` runtime/constexpr conformance test; `main` normally invokes the test function and also uses `static_assert` when constant evaluation is expected.
- The source contains `TEST_STD_VER` conditionals, so some checks vary by selected language standard or libc++ test configuration.
