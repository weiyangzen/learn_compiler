# Research: sources/llvm-project/libcxx/test/std/language.support/support.limits/support.limits.general/regex.version.compile.pass.cpp

## Purpose
This generated test validates the feature-test macro contribution of `<regex>`. It checks nonmember container access availability through the regex header.

## Important APIs and data structures
The tested macro is `__cpp_lib_nonmember_container_access`, expected to have value `201411L` in C++17 and later. The file does not exercise regex runtime APIs; it verifies the header-level feature signal.

## Control flow
The source includes `<regex>` and `test_macros.h`, then branches on `TEST_STD_VER`. Pre-C++17 modes reject the macro. C++17 and all later branches require `__cpp_lib_nonmember_container_access == 201411L`.

## Dependencies
The file is marked `// UNSUPPORTED: no-localization`, reflecting regex's dependence on localization support in this test setup. It depends on `<regex>`, `test_macros.h`, and generated support-limits metadata.

## Integration points
This test integrates `<regex>` with the shared nonmember container access macro checked in several container-like headers and with `<version>`.

## Risks
The risk is cross-header inconsistency: generic code expects the same macro state regardless of whether it includes `<regex>` or a container header. Localization-disabled builds must skip the test to avoid false failures.

## Test/build signals
Lit skip behavior for `no-localization` and compile success in enabled builds are the relevant signals. A wrong macro state produces a compile-time `#error`.
