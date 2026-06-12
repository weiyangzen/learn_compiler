# Research: sources/gcc/libstdc++-v3/testsuite/util/testsuite_iterators.h

## Purpose
Implements a comprehensive suite of iterator wrappers and range facades that model standard iterator categories as strictly as possible. Tests use them to verify algorithms and ranges code against hostile but standards-conforming iterators instead of raw pointers.

## Important APIs/data structures
- Validation macro `ITERATOR_VERIFY`, enabled unless `DISABLE_ITERATOR_DEBUG` is defined.
- State containers: `BoundsContainer<T>`, `OutputContainer<T>`.
- Output support: `WritableObject<T>`, `output_iterator_wrapper<T>`.
- Legacy iterator hierarchy: `input_iterator_wrapper<T>`, `forward_iterator_wrapper<T>`, `bidirectional_iterator_wrapper<T>`, `random_access_iterator_wrapper<T>`, `proxy_random_access_iterator_wrapper<T>`.
- Proxies: input post-increment proxy, `subscript_proxy<T>`.
- Adapter container `test_container<T, ItType>` and aliases like `input_container`, `forward_container`, `random_access_container`.
- C++20 additions: `contiguous_iterator_wrapper<T>`, move-only `input_iterator_wrapper_nocopy<T>`, rvalue-dereference `input_iterator_wrapper_rval<T>`.
- Range facades: `test_range`, `test_range_nocopy`, `test_sized_range`, `test_sized_range_sized_sent`, and category aliases such as `test_forward_range`, `test_input_sized_range`.
- Utility `is_customization_point_object(T&)`.

## Control flow
- Wrappers maintain shared bounds/state and aggressively verify that dereference, increment, decrement, comparison, and write operations occur only when permitted by the category rules.
- `input_iterator_wrapper` mutates the shared `first` pointer on increment so stale copies become invalid in the way single-pass iterators are expected to behave.
- `output_iterator_wrapper` tracks which elements have been written and how far iterators have advanced to reject illegal repeated writes or increments.
- Random-access wrappers implement arithmetic and comparisons while deleting overloads that would allow the wrong difference type.
- `test_container` exposes `begin`, `end`, indexed iterator construction, and size using one of the wrapper families over an underlying pointer range.
- C++20 `test_range` types wrap iterator families in minimal range/sentinel shapes, with special handling for default-initializability and sized sentinels.

## Dependencies
- Local support header `<testsuite_hooks.h>`.
- Standard iterator type tags from `<bits/stl_iterator_base_types.h>`.
- C++11 `<utility>`, and C++20 internal `<bits/max_size_type.h>` for contiguous-iterator difference type stress.

## Integration points
- Widely used by algorithm, iterator, and ranges tests that need non-pointer iterators with precise category semantics.
- The file intentionally models corner cases that can break implementations assuming multipass input iterators, pointer-like random-access iterators, or copyable input iterators.
- Range wrappers let C++20 tests cover borrowed-range and sentinel interactions without bespoke fixtures in every file.

## Risks
- Strict validation can make benign-looking test code fail if it accidentally relies on stronger iterator guarantees than the category allows.
- Some wrappers use libstdc++ internals such as `std::ranges::__detail::__max_diff_type`, so they are not portable.
- Shared mutable state means wrappers are not thread-safe and can be invalidated by iterator copies in ways that surprise readers unfamiliar with single-pass semantics.

## Test/build signals
- Strongly language-mode dependent: C++11 adds move/deleted overload handling, C++20 adds contiguous iterators and range types.
- Mostly header-only; failures appear as either assertions at runtime or concept/substitution failures at compile time.
- The deliberate deletion of certain operators is a clear signal that tests are checking exact standard requirements, not just approximate behavior.
