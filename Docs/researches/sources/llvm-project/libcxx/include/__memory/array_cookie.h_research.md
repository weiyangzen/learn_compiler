# Research: sources/llvm-project/libcxx/include/__memory/array_cookie.h

## Purpose
Models ABI-specific array-new cookies so libc++ can recover element counts where the ABI guarantees a cookie.

## Important APIs/Data Structures
Defines `__has_array_cookie<T>`, `__itanium_array_cookie`, `__arm_array_cookie<T>`, and `__get_array_cookie(T const*)`.

## Control Flow
Preprocessor branches select Itanium, Itanium-with-ARM-differences, or no-cookie behavior. `__get_array_cookie` statically rejects types without guaranteed cookies, computes the cookie location before the array pointer, and returns the element count.

## Dependencies
Depends on ABI configuration macros, `size_t`, `addressof`, trivially-destructible traits, and negation traits.

## Integration Points
Used by library internals that need array allocation counts under known ABIs.

## Risks
This is ABI-layout-sensitive. Sanitizer interaction is explicitly handled with no-address-sanitize annotation. Incorrect padding or alignment assumptions would read the wrong memory.

## Test/Build Signals
Signals include Itanium and ARM ABI builds, trivially versus non-trivially destructible arrays, sanitizer configurations, and compile-time rejection on unsupported ABIs.
