# Research: sources/llvm-project/libcxx/test/std/ranges/range.adaptors/range.split/constraints.compile.pass.cpp

## Purpose

This file covers compile-time constructor and adaptor constraints for the libc++ split ranges adaptor. It belongs to the scoped libc++ ranges adaptor test subset and should be read as a conformance test for `std::ranges::split_view` and `std::views::split`, not as production implementation code. Source synopsis/comments call out: `UNSUPPORTED: c++03, c++11, c++14, c++17` `template<forward_range V, forward_range Pattern>` `class split_view;`.

## Important APIs/Data Structures

- Primary standard surface: `std::ranges::split_view` and `std::views::split`; this file specifically exercises the named constructor, adaptor, or conformance surface.
- Referenced standard ranges APIs include `std::ranges::split_view`, `std::ranges::subrange`.
- Notable declarations in the file: `template <class It>`; `using Range = std::ranges::subrange<It, sentinel_wrapper<It>>;`; `template <class View, class Pattern>`; `struct NotAView {`; `struct Foo {};`.

## Control Flow

Runtime `assert` calls verify observable iterator positions, dereferenced values, equality, sizes, or produced subranges. Additional `static_assert` checks validate concepts, overload availability, associated types, and `noexcept` or constraint behavior.

## Dependencies

- Standard/library headers: `ranges`.
- Local libc++ test support headers: `test_macros.h`, `test_iterators.h`. Dependencies outside this work item are noted only as included helpers, not researched separately.

## Integration Points

The file integrates with libc++ ranges adaptor tests for split view. It validates `<ranges>` behavior through public constructors, adaptor objects, iterators, sentinels, and helper ranges from the libc++ test support layer. The report path mirrors the source path so higher-level research indexes can map this exact test back to its source file.

## Risks

Split view is sensitive to delimiter search state, empty-field production, common versus non-common sentinels, and iterator equality at the end of the final subrange. Constructor constraints and `views::all` wrapping are common regression points. Const-qualified overload behavior is part of the regression surface. The test should not be simplified to only happy-path iteration because many failures are constraint, overload, or associated-type regressions rather than obvious wrong output.

## Test/Build Signals

- Standard mode signal: this split test is intended for C++20 or later; explicit lit annotations are `UNSUPPORTED: c++03, c++11, c++14, c++17`.
- Assertion mix: 6 compile-time assertion(s), 0 runtime assertion(s), and 0 explicit same-type/concept identity check(s) were detected.
- The filename or assertion profile makes this primarily a compile-time conformance check; successful compilation is the main pass signal.
