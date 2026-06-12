# Research: sources/llvm-project/libc/src/__support/macros/config.h

## Purpose
Defines compiler/platform configuration shims and the `LIBC_NAMESPACE_DECL` namespace-visibility macro.

## Important APIs/Data Structures
- `LIBC_HAS_FEATURE(f)` wraps Clang `__has_feature` or returns zero.
- MSVC shims define builtin equivalents for trap, expect, unreachable, prefetch, and some type-trait builtins.
- `LIBC_NAMESPACE_DECL` applies hidden visibility on Clang and falls back to `LIBC_NAMESPACE` elsewhere.

## Control Flow
- The header includes compiler and architecture property detection first.
- MSVC-specific replacements are selected under `LIBC_COMPILER_IS_MSVC`.
- `LIBC_ENABLE_CONSTEXPR` defaults to zero unless configured before inclusion.

## Dependencies
- Depends on `properties/architectures.h` and `properties/compiler.h`.
- Includes `<intrin.h>` on MSVC.

## Integration Points
- Included by nearly every libc support header for namespace and feature-detection infrastructure.
- Hidden namespace visibility helps avoid unwanted dynamic relocations for internal C++ symbols.

## Risks
- Namespace visibility affects codegen and ABI boundaries; changes have broad binary impact.
- MSVC builtin shims must match semantic expectations of code written for Clang/GCC builtins.

## Test/Build Signals
- Compile tests should validate Clang hidden namespace syntax, GCC fallback, and MSVC shim compilation.
- Symbol visibility checks should verify internal C++ names are hidden where intended.
