# Research: sources/gcc/libstdc++-v3/include/pstl/glue_algorithm_defs.h

## Purpose

`glue_algorithm_defs.h` is the public declaration surface for PSTL algorithm overloads injected into `namespace std`. It does not implement the algorithms; it declares the execution-policy-enabled overload set that mirrors a large portion of the standard algorithm library and constrains those overloads so they participate only for recognized PSTL execution policies.

## Important APIs/Data Structures

- Every declaration returns through `__pstl::__internal::__enable_if_execution_policy<_ExecutionPolicy, ...>`, which is the main overload-participation mechanism imported from `execution_defs.h`.
- The file groups declarations by standard algorithm sections, including:
  - Predicate/search family: `any_of`, `all_of`, `none_of`, `find_if`, `find_if_not`, `find`, `find_end`, `find_first_of`, `adjacent_find`, `search`, `search_n`
  - Traversal/counting: `for_each`, `for_each_n`, `count`, `count_if`
  - Copy/move/transform/replace/fill/generate/remove/unique/reverse/rotate/partition families
  - Sorting and ordering family: `sort`, `stable_sort`, `partial_sort`, `partial_sort_copy`, `nth_element`, `is_sorted`, `is_sorted_until`
  - Merge/set/heap family: `merge`, `inplace_merge`, `includes`, `set_union`, `set_intersection`, `set_difference`, `set_symmetric_difference`, `is_heap`, `is_heap_until`
  - Comparison/minmax family: `equal`, `mismatch`, `min_element`, `max_element`, `minmax_element`, `lexicographical_compare`
- The declarations use standard iterator-associated return types such as `iterator_traits<_ForwardIterator>::difference_type` and `std::pair<...>` to match STL conventions.
- `_GLIBCXX26_ALGO_DEF_VAL_T(...)` appears in several value-taking overloads, indicating version- or configuration-specific support for defaulted value-type deduction in algorithm declarations.

## Control Flow

- There is no algorithmic runtime control flow in this header. Its role is declaration and overload shaping only.
- Compile-time control is provided by `__enable_if_execution_policy`, which excludes these overloads unless the first argument is one of the PSTL execution policies.
- The declarations are organized in standard clause order, which mirrors how later implementation headers map them to internal PSTL patterns and backend dispatch.
- Because this is a declarations-only layer, actual execution routing happens elsewhere: policy validation comes from `execution_defs.h`, tag selection from `execution_impl.h`, and algorithm bodies from implementation headers such as `algorithm_impl.h`.

## Dependencies

- Includes `<bits/stl_iterator_base_types.h>` and `<bits/stl_pair.h>` for iterator and pair types used in signatures.
- Includes `execution_defs.h` for execution-policy recognition and SFINAE gating.
- Depends on libstdc++ configuration macros such as `_GLIBCXX26_ALGO_DEF_VAL_T`.

## Integration Points

- This file is the bridge between user-facing `std::algorithm(policy, ...)` syntax and the internal PSTL implementation stack.
- The declarations here are expected to match corresponding definitions in other PSTL glue/implementation headers; if a declaration exists here without a matching definition, users will see linkage or template instantiation failures.
- The overload set directly reflects the capabilities provided by `algorithm_impl.h` and neighboring implementation files. The breadth of declarations here signals which parts of the standard algorithm library are intended to support execution policies in this libstdc++ PSTL layer.
- Since the names live in `namespace std`, signature correctness and standards conformance matter more here than backend details.

## Risks

- Because this file only declares APIs, drift between declarations here and actual definitions elsewhere is a real maintenance risk.
- The overload set is large and signature-heavy. Small type mismatches in iterator categories, return types, or value-type deduction macros can create difficult template diagnostics for users.
- The file depends on internal libstdc++ macros and helper aliases, so portability outside the intended libstdc++ build environment is limited.
- Inclusion into `namespace std` makes mistakes more serious: an incorrect declaration can interfere with standard overload resolution or expose nonconforming signatures broadly.

## Test/Build Signals

- The main signal is successful compilation and resolution of policy-based `std::` algorithm calls across the declared families.
- Because the file is declaration-only, breakage often appears indirectly as missing definitions, SFINAE failures, or ambiguous overloads when compiling PSTL call sites.
- The breadth of declarations provides a checklist for coverage: tests that instantiate representative algorithms from each group are needed to validate that the rest of the PSTL implementation stack stays synchronized with this surface.
