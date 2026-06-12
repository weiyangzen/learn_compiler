# Research: sources/llvm-project/libc/src/locale/newlocale.h

## Purpose
Declares the `newlocale` locale entrypoint.

## Important APIs/Data Structures
- Declarations: `locale_t newlocale(int category_mask, const char *locale_name, locale_t base)`.
- The important API is the namespace-scoped `newlocale` prototype or `LLVM_LIBC_FUNCTION` export using `locale_t`, masks, locale names, or `lconv` as appropriate.

## Control Flow
The visible flow is wrapper-style: validate or normalize inputs, delegate to internal locale support or return the C/POSIX locale object data, and report null/error values where unsupported. Headers contain only declarations.

## Dependencies
- Includes: `hdr/types/locale_t.h`, `src/__support/macros/config.h`.
- Notable helper references: `LIBC_NAMESPACE_DECL`.

## Integration Points
`src/locale/CMakeLists.txt` registers this file in the locale entrypoint graph.

## Risks
- Main risks are ABI/signature drift from public headers, missing build dependencies, and thin wrappers silently diverging from the support routine semantics they delegate to.

## Test/Build Signals
- Build signal is successful inclusion by the matching implementation and public header generation without duplicate or mismatched declarations.
- Runtime signal should come from libc unit tests or integration tests for the corresponding public API, especially boundary/error cases noted above.
