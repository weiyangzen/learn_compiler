# Research: sources/llvm-project/libcxx/test/std/ranges/range.adaptors/range.split/ctad.compile.pass.cpp

## Purpose

This file covers class template argument deduction guides for the libc++ split ranges adaptor. It belongs to the scoped libc++ ranges adaptor test subset and should be read as a conformance test for `std::ranges::split_view` and `std::views::split`, not as production implementation code. Source synopsis/comments call out: `UNSUPPORTED: c++03, c++11, c++14, c++17` `template <class R, class P>` `template <input_range R>`.

## Important APIs/Data Structures

- Primary standard surface: `std::ranges::split_view` and `std::views::split`; this file specifically exercises the named constructor, adaptor, or conformance surface.
- Referenced standard ranges APIs include `std::ranges::owning_view`, `std::ranges::ref_view`, `std::ranges::single_view`, `std::ranges::split_view`, `std::ranges::view_base`, `std::views::all_t`.
- Notable declarations in the file: `struct Container {`; `struct View : std::ranges::view_base {`; `template <class I1, class I2, class ExpectedView, class ExpectedPattern>`; `constexpr void test() {`; `constexpr void testCtad() {`.

## Control Flow

Runtime `assert` calls verify observable iterator positions, dereferenced values, equality, sizes, or produced subranges. Additional `static_assert` checks validate concepts, overload availability, associated types, and `noexcept` or constraint behavior. The test also exercises adaptor-object call syntax or pipe syntax, so failures can come from closure object plumbing as well as the view type itself.

## Dependencies

- Standard/library headers: `concepts`, `ranges`, `type_traits`, `utility`.

## Integration Points

The file integrates with libc++ ranges adaptor tests for split view. It validates `<ranges>` behavior through public constructors, adaptor objects, iterators, sentinels, and helper ranges from the libc++ test support layer. The report path mirrors the source path so higher-level research indexes can map this exact test back to its source file.

## Risks

Split view is sensitive to delimiter search state, empty-field production, common versus non-common sentinels, and iterator equality at the end of the final subrange. Constructor constraints and `views::all` wrapping are common regression points. Const-qualified overload behavior is part of the regression surface. The test should not be simplified to only happy-path iteration because many failures are constraint, overload, or associated-type regressions rather than obvious wrong output.

## Test/Build Signals

- Standard mode signal: this split test is intended for C++20 or later; explicit lit annotations are `UNSUPPORTED: c++03, c++11, c++14, c++17`.
- Assertion mix: 1 compile-time assertion(s), 0 runtime assertion(s), and 0 explicit same-type/concept identity check(s) were detected.
- The filename or assertion profile makes this primarily a compile-time conformance check; successful compilation is the main pass signal.
