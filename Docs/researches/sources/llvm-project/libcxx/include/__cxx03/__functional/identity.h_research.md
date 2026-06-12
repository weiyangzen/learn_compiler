# Research: sources/llvm-project/libcxx/include/__cxx03/__functional/identity.h

## Purpose
Defines libc++ internal `__identity` and `__is_identity` helpers used to detect identity projections/function objects.

## Important APIs/Data Structures
Primary declarations and helpers observed in this header include `__is_identity`, `__identity`, `void`. Notable configuration or feature switches include standard libc++ include guards/configuration only.

## Control Flow
Constructors store the wrapped callable, pointer, predicate, or bound value; `operator()` forwards arguments to the stored operation; helper factories return the adaptor with deduced template arguments. Trait-only headers resolve behavior at compile time through partial specialization.

## Dependencies
Direct includes: `<__cxx03/__config>`, `<__cxx03/__fwd/functional.h>`, `<__cxx03/__type_traits/integral_constant.h>`, `<__cxx03/__utility/forward.h>`.

## Integration Points
Forms part of C++03 `<functional>` and supports bind placeholders, callable wrappers, comparison/arithmetic functors, unordered-container hashing, and legacy adaptable function APIs.

## Risks
Legacy adaptors depend on nested typedefs and C++03-compatible signatures. Small declaration changes can break old user functors, overload resolution, deprecated API availability, or ABI-visible adaptor layout.

## Test/Build Signals
Run functional conformance tests for typedef availability, const calls, factory helpers, invocation behavior, and old-style user-defined functors.
