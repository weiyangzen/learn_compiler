# Research: sources/llvm-project/libcxx/include/__cxx03/__functional/reference_wrapper.h

## Purpose
Defines `std::reference_wrapper`, `ref`, `cref`, and invocation forwarding for storing references in value-oriented APIs.

## Important APIs/Data Structures
Primary declarations and helpers observed in this header include `_LIBCPP_TEMPLATE_VIS`, `type`, `__fun`, `NOLINT`, `reference_wrapper`, `addressof`, `get`, `ref`, `cref`. Notable configuration or feature switches include standard libc++ include guards/configuration only.

## Control Flow
Constructors store the wrapped callable, pointer, predicate, or bound value; `operator()` forwards arguments to the stored operation; helper factories return the adaptor with deduced template arguments. Trait-only headers resolve behavior at compile time through partial specialization.

## Dependencies
Direct includes: `<__cxx03/__config>`, `<__cxx03/__functional/weak_result_type.h>`, `<__cxx03/__memory/addressof.h>`, `<__cxx03/__type_traits/enable_if.h>`, `<__cxx03/__type_traits/invoke.h>`, `<__cxx03/__type_traits/is_const.h>`, `<__cxx03/__type_traits/remove_cvref.h>`, `<__cxx03/__type_traits/void_t.h>`, `<__cxx03/__utility/declval.h>`, `<__cxx03/__utility/forward.h>`.

## Integration Points
Forms part of C++03 `<functional>` and supports bind placeholders, callable wrappers, comparison/arithmetic functors, unordered-container hashing, and legacy adaptable function APIs.

## Risks
Legacy adaptors depend on nested typedefs and C++03-compatible signatures. Small declaration changes can break old user functors, overload resolution, deprecated API availability, or ABI-visible adaptor layout.

## Test/Build Signals
Run functional conformance tests for typedef availability, const calls, factory helpers, invocation behavior, and old-style user-defined functors.
