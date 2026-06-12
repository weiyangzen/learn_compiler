# Research: sources/llvm-project/libcxx/test/std/ranges/range.adaptors/range.lazy.split/types.h

## Purpose

This file defines the reusable mock views and iterator aliases used by the lazy split conformance tests. It belongs to the scoped libc++ ranges adaptor test subset and should be read as a conformance test for `std::ranges::lazy_split_view` and `std::views::lazy_split`, not as production implementation code.

Type identity is part of the contract; a passing runtime result alone would not satisfy the test.

## Important APIs/Data Structures

- Primary standard surface: `std::ranges::lazy_split_view` and `std::views::lazy_split`; this file specifically exercises the named constructor, adaptor, or conformance surface.
- Referenced standard ranges APIs include `std::ranges::__tiny_range`, `std::ranges::forward_range`, `std::ranges::input_range`, `std::ranges::iterator_t`, `std::ranges::lazy_split_view`, `std::ranges::split_view`, `std::ranges::view`, `std::ranges::view_base`.
- Local fixtures or aliases visible in this listed source include `CopyableView`, `ForwardView`, `ForwardDiffView`, `ForwardOnlyIfNonConstView`, `InputView`, `ForwardTinyView`, `SplitViewCopyable`, `OuterIterCopyable`, `ValueTypeCopyable`, `InnerIterCopyable`, `BaseIterCopyable`, `SplitViewForward`.
- Notable declarations in the file: `struct CopyableView : std::ranges::view_base {`; `constexpr bool operator==(const CopyableView& rhs) const { return view_ == rhs.view_; }`; `struct ForwardView : std::ranges::view_base {`; `struct ForwardDiffView : std::ranges::view_base {`; `template <class It>`; `class almost_forward_iterator {`; `template <class U> friend class almost_forward_iterator;`; `using iterator_category = std::forward_iterator_tag;`.
- Because this is a helper header, its exported test data structures are the core artifact; consuming tests instantiate them to force view, copyability, constness, sentinel, and iterator-category combinations.

## Control Flow

The header declares helper ranges and iterators, then validates their concepts with `static_assert`. There is no `main`; test translation units include the header to instantiate adaptor scenarios with controlled range category, constness, copyability, and sentinel behavior.

## Dependencies

- Standard/library headers: `concepts`, `cstddef`, `ranges`, `string`, `string_view`, `type_traits`.
- Local libc++ test support headers: `test_macros.h`, `test_iterators.h`. Dependencies outside this work item are noted only as included helpers, not researched separately.

## Integration Points

The file integrates with libc++ ranges conformance coverage for lazy split. Its results exercise the implementation in `<ranges>` plus libc++ test iterator helpers and, for nested iterator tests, the exposition-only outer/inner/value machinery exposed through public behavior. The report path mirrors the source path so higher-level research indexes can map this exact test back to its source file.

## Risks

Lazy split is sensitive to iterator invalidation, one-pass input ranges, empty pattern semantics, and the boundary between the outer iterator and inner value view. Regressions often appear only when delimiters are ranges rather than scalar values, when const and non-const iterator types differ, or when post-increment crosses a delimiter. Const-qualified overload behavior is part of the regression surface. The test should not be simplified to only happy-path iteration because many failures are constraint, overload, or associated-type regressions rather than obvious wrong output.

## Test/Build Signals

- Standard mode signal: this lazy split test is intended for C++20 or later; explicit lit annotations are not present in the extracted comments.
- Assertion mix: 26 compile-time assertion(s), 0 runtime assertion(s), and 3 explicit same-type/concept identity check(s) were detected.
- The filename or assertion profile makes this primarily a compile-time conformance check; successful compilation is the main pass signal.
