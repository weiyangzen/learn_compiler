# Research: sources/gcc/libstdc++-v3/src/c++98/ios_failure.cc

## Purpose
This file implements the classic `ios_base::failure` exception object and related ABI bridge helpers for dual-ABI builds.

## Important APIs/Data Structures
- `ios_base::failure::failure(const string&)`
- `ios_base::failure::~failure()`
- `ios_base::failure::what() const`
- `__throw_ios_failure(...)`
- Dual-ABI RTTI helpers: `__construct_ios_failure`, `__destroy_ios_failure`, `__is_ios_failure_handler`

## Control Flow
The file splits along ABI configuration:
1. In all cases, it stores the message and returns it from `what()`.
2. Under `_GLIBCXX_USE_DUAL_ABI`, the throw helper lives elsewhere, and this file instead exposes construction/destruction/type-match helpers used to bridge gcc4-compatible `ios::failure` objects.
3. Without dual ABI, `__throw_ios_failure` throws `ios::failure` directly, with optional NLS translation.

## Dependencies
- `_GLIBCXX_USE_CXX11_ABI 0`
- `<ios>`
- Optional RTTI support via `<cxxabi.h>` and `<typeinfo>`
- Optional gettext support via `_GLIBCXX_USE_NLS`

## Integration Points
- Connected to libstdc++ exception throwing paths that need to report iostream failures.
- In dual-ABI mode, interoperates with alternate throw implementations in newer source partitions.

## Risks
- ABI-compatibility code is sensitive to object size/alignment assumptions, which are guarded here with old-style static assertions.
- Behavior differs notably depending on dual ABI and RTTI settings.
- Translated messages depend on NLS configuration.

## Test/Build Signals
- Build guards around RTTI and dual ABI are a strong signal that multiple binary layouts are supported intentionally.
- Runtime validation should cover direct throws, `what()` content, and cross-ABI handler matching where applicable.
