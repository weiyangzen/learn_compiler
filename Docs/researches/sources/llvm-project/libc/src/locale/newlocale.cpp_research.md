# Research: sources/llvm-project/libc/src/locale/newlocale.cpp

## Purpose
Implements the `newlocale` locale entrypoint.

## Important APIs/Data Structures
- Exported functions: `locale_t newlocale(int category_mask, const char *locale_name, locale_t)`.
- Declarations: `cpp::string_view name(locale_name)`.
- The important API is the namespace-scoped `newlocale` prototype or `LLVM_LIBC_FUNCTION` export using `locale_t`, masks, locale names, or `lconv` as appropriate.

## Control Flow
The visible flow is wrapper-style: validate or normalize inputs, delegate to internal locale support or return the C/POSIX locale object data, and report null/error values where unsupported. Headers contain only declarations.

## Dependencies
- Includes: `src/locale/newlocale.h`, `hdr/locale_macros.h`, `src/__support/CPP/string_view.h`, `src/__support/common.h`, `src/__support/macros/config.h`, `src/locale/locale.h`.
- Notable helper references: `LIBC_NAMESPACE_DECL`, `LLVM_LIBC_FUNCTION`, `cpp::string_view`.

## Integration Points
`src/locale/CMakeLists.txt` registers this file in the locale entrypoint graph.

## Risks
- Main risks are ABI/signature drift from public headers, missing build dependencies, and thin wrappers silently diverging from the support routine semantics they delegate to.

## Test/Build Signals
- Build signal is successful compilation of the entrypoint object registered by the nearby CMake manifest.
- Runtime signal should come from libc unit tests or integration tests for the corresponding public API, especially boundary/error cases noted above.
