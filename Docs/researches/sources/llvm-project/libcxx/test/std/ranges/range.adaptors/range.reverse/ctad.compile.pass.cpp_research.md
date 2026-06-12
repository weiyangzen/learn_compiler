# Research: sources/llvm-project/libcxx/test/std/ranges/range.adaptors/range.reverse/ctad.compile.pass.cpp

## Purpose

This file covers class template argument deduction guides for the libc++ reverse ranges adaptor. It belongs to the scoped libc++ ranges adaptor test subset and should be read as a conformance test for `std::ranges::reverse_view` and `std::views::reverse`, not as production implementation code. Source synopsis/comments call out: `UNSUPPORTED: c++03, c++11, c++14, c++17` `template<class R>`.

Type identity is part of the contract; a passing runtime result alone would not satisfy the test.

## Important APIs/Data Structures

- Primary standard surface: `std::ranges::reverse_view` and `std::views::reverse`; this file specifically exercises the named constructor, adaptor, or conformance surface.
- Referenced standard ranges APIs include `std::ranges::enable_borrowed_range`, `std::ranges::owning_view`, `std::ranges::ref_view`, `std::ranges::reverse_view`, `std::ranges::view_base`, `std::views::all_t`.
- Notable declarations in the file: `struct View : std::ranges::view_base {`; `struct Range {`; `struct BorrowedRange {`; `template<>`.

## Control Flow

Runtime `assert` calls verify observable iterator positions, dereferenced values, equality, sizes, or produced subranges. Additional `static_assert` checks validate concepts, overload availability, associated types, and `noexcept` or constraint behavior. The test also exercises adaptor-object call syntax or pipe syntax, so failures can come from closure object plumbing as well as the view type itself.

## Dependencies

- Standard/library headers: `ranges`, `concepts`, `utility`.
- Local libc++ test support headers: `test_iterators.h`. Dependencies outside this work item are noted only as included helpers, not researched separately.

## Integration Points

The file integrates with libc++ ranges adaptor tests for reverse view. It checks that `<ranges>` composes correctly with `std::reverse_iterator`, `std::ranges::subrange`, borrowed-range traits, and the shared test iterator abstractions. The report path mirrors the source path so higher-level research indexes can map this exact test back to its source file.

## Risks

Reverse view depends on bidirectional iteration and on caching or materializing `end()` for non-common ranges. Regressions can affect move-only views, const overload availability, reverse iterator base positions, and adaptor optimizations that avoid double wrapping. Const-qualified overload behavior is part of the regression surface. The test should not be simplified to only happy-path iteration because many failures are constraint, overload, or associated-type regressions rather than obvious wrong output.

## Test/Build Signals

- Standard mode signal: this reverse test is intended for C++20 or later; explicit lit annotations are `UNSUPPORTED: c++03, c++11, c++14, c++17`.
- Assertion mix: 6 compile-time assertion(s), 0 runtime assertion(s), and 6 explicit same-type/concept identity check(s) were detected.
- The filename or assertion profile makes this primarily a compile-time conformance check; successful compilation is the main pass signal.
