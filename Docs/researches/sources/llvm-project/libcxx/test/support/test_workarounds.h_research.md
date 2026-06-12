# Research: sources/llvm-project/libcxx/test/support/test_workarounds.h

## Purpose
Centralizes named compiler workaround macros for known EDG and MSVC test-suite limitations.

## Important APIs/Data Structures
TEST_WORKAROUND_EDG_EXPLICIT_CONSTEXPR, TEST_WORKAROUND_MSVC_BROKEN_IS_TRIVIALLY_COPYABLE, TEST_WORKAROUND_MSVC_BROKEN_ZA_CTOR_CHECK.

## Control Flow
Preprocessor-only control flow checks compiler macros from test_macros.h and defines workaround feature flags for downstream conditional code.

## Dependencies
Depends on test_macros.h and compiler-defined _MSC_VER/_MSC_EXTENSIONS state.

## Integration Points
Included by support headers and tests that need to conditionalize behavior around specific front-end bugs.

## Risks
Stale workaround gates can mask fixed compiler behavior or fail to cover affected versions. The macros are intentionally narrow and should not become broad feature detection.

## Test/Build Signals
Build signals are conditional compilation outcomes in downstream tests; this file has no standalone runtime behavior.
