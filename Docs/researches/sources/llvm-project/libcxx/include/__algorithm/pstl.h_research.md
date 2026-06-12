# Research: sources/llvm-project/libcxx/include/__algorithm/pstl.h

## Purpose

`pstl.h` declares execution-policy overloads that route standard algorithms into libc++'s PSTL backend.

## Important APIs/Data Structures

The file uses `_LIBCPP_REQUIRE_CPP17_*` constraints, `__pstl::__handle_exception`, and backend selection through `__select_backend` for overloads such as copy, count, equal, find, for_each, generate, merge, move, replace, sort, stable_sort, transform, and is_sorted. Visible declarations/signals in this header include `_ExecutionPolicy`, `_ForwardIterator`, `_Predicate`, `_RawPolicy`, `_Pred`, `_ForwardOutIterator`, `_Size`, `_Tp`, `_ForwardIterator1`, `_ForwardIterator2`, `_Function`, `_Generator`, `_Comp`, `_RandomAccessIterator`, ....

## Control Flow

Each overload validates iterator category/output requirements, forwards the execution policy and iterators, and delegates to `__handle_exception` for backend execution and exception semantics.

## Dependencies

Direct dependencies are support headers `__config`, `__undef_macros`.

## Integration Points

It integrates public parallel algorithm overloads with the configured PSTL implementation while preserving standard overload participation rules.

## Risks

SFINAE constraints, backend availability, and exception handling under parallel policies are the highest-risk areas; output iterator validation must match algorithm requirements.

## Test/Build Signals

Build signals include C++17 execution-policy overload availability, PSTL backend compilation, policy dispatch tests, exception behavior tests, and iterator-category negative tests.
