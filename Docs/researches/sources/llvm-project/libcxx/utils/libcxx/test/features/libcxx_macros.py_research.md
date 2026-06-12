# Research: sources/llvm-project/libcxx/utils/libcxx/test/features/libcxx_macros.py

## Purpose
This module turns libc++ configuration macros from `<__config>` into lit features.

## Important APIs and Data Structures
It exports `features`. `macros` maps value-bearing macros to feature prefixes, `true_false_macros` maps `== 1` macros to features, and `inverted_macros` maps `== 0` macros to negative capability features such as `no-filesystem` and `no-threads`. It also adds hardening-mode features through runtime probe programs.

## Control Flow
At import time, the module appends `Feature` objects for each mapping. During evaluation, each feature calls `compilerMacros(cfg)`, checks macro presence/value, and generates a feature name, sometimes including `=<value>`. For hardening modes, it builds and runs a small program comparing `_LIBCPP_HARDENING_MODE` to each known mode constant.

## Dependencies
It imports `Feature`, `compilerMacros`, and `programSucceeds` from the DSL. It depends on the configured compiler being able to include `<__config>`.

## Integration Points
Tests use these features to adapt to libc++ ABI options, disabled facilities, vendor availability markup, random device support, Unicode support, and hardening mode.

## Risks
The macro mapping must stay synchronized with `<__config>`. Duplicate dictionary keys collapse in Python, so repeated keys do not create multiple features. Dynamic feature-name lambdas call `compilerMacros()` repeatedly, relying on DSL memoization for performance.

## Test/Build Signals
Lit available features should reflect the configured libc++ build options. Tests annotated with `no-localization`, `no-threads`, hardening modes, or ABI features should select correctly.
