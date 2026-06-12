# Research: sources/llvm-project/libcxx/include/__cxx03/__debug_utils/strict_weak_ordering_check.h

## Purpose
Provides the debug hardening check used after sorting algorithms to validate that a comparator behaved as a strict weak ordering over the sorted random-access range.

## Important APIs/Data Structures
Primary declarations and helpers observed in this header include `__check_strict_weak_ordering_sorted`, `__diff_t`, `_Comp_ref`, `__libcpp_is_constant_evaluated`, `__comp`. Notable configuration or feature switches include `_LIBCPP_HARDENING_MODE`.

## Control Flow
The header is primarily declarations and inline templates selected by preprocessor feature gates.

## Dependencies
Direct includes: `<__cxx03/__config>`, `<__cxx03/__algorithm/comp_ref_type.h>`, `<__cxx03/__algorithm/is_sorted.h>`, `<__cxx03/__assert>`, `<__cxx03/__iterator/iterator_traits.h>`, `<__cxx03/__type_traits/is_constant_evaluated.h>`.

## Integration Points
Integrated through direct inclusion by adjacent libc++ internal headers.

## Risks
The main risk is compatibility with adjacent libc++ declarations and platform ABI expectations.

## Test/Build Signals
Compile-only and ABI smoke tests are the primary signal.
