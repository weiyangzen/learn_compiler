# Research: sources/llvm-project/libcxx/utils/libcxx/test/features/compiler.py

## Purpose
This module detects compiler families and versions for libc++ lit tests.

## Important APIs and Data Structures
It exports `features`, a list of `Feature` objects. Helper lambdas inspect `compilerMacros(cfg)` for Clang, AppleClang, GCC, MSVC, and cl.exe-like drivers. Feature names include generic families (`clang`, `gcc`, `msvc`, `apple-clang`), versioned features, and warning-style features.

## Control Flow
During feature evaluation, predefined compiler macros are queried and matched. GCC additionally applies compile flags disabling deprecation, placement-new, and class-memaccess warnings, and adds `GCC-ALWAYS_INLINE-FIXME`.

## Dependencies
It imports `compilerMacros`, `Feature`, `AddCompileFlag`, and `AddFeature` from `libcxx.test.dsl`. It depends on successful macro extraction through the configured compiler.

## Integration Points
Other feature modules and tests use compiler-family/version features to conditionally enable flags, skip unsupported tests, or mark compiler-specific expected failures.

## Risks
Compiler detection is macro-based; Clang also defines `__GNUC__`, so the ordering and `_isGCC` exclusion are important. Dynamic feature names assume version macros exist once the family predicate passes. GCC warning suppressions affect all later tests in that configuration.

## Test/Build Signals
Lit notes should show exactly one major compiler family for typical configurations, plus versioned features. Unsupported flag failures during GCC action application indicate compiler behavior changed.
