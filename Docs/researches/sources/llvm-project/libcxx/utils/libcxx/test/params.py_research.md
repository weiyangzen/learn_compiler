# Research: sources/llvm-project/libcxx/utils/libcxx/test/params.py

## Purpose
Defines libc++ lit test-suite parameters. It translates user/CMake-selected knobs such as compiler, target triple, language standard, modules, sanitizers, hardening, executor, benchmarks, and experimental-library support into lit features, substitutions, compile flags, link flags, and runtime behavior.

## Important APIs/Data Structures
The main exported object is `DEFAULT_PARAMETERS`, a list of `Parameter` instances from `libcxx.test.dsl`. Helper functions include `getStdFlag`, `getDefaultStdValue`, optimization flag selectors, and clang-tidy discovery helpers. `_warningFlags` and `_allStandards` encode the default warning policy and supported standard modes.

## Control Flow
At configuration time, each `Parameter` default is resolved, then its `actions` lambda emits DSL actions such as `AddFeature`, `AddCompileFlag`, `PrependLinkFlag`, and `AddSubstitution`. Several actions probe compiler support before adding flags.

## Dependencies
Depends on Python `sys`, `re`, `shlex`, `pathlib`, the libc++ test DSL, and compiler feature helpers from `libcxx.test.features.compiler`.

## Integration Points
Consumed by libc++ lit configuration files and by `test-at-commit` generated configs. Its features are referenced throughout libc++ tests for `UNSUPPORTED`, `REQUIRES`, and substitution expansion.

## Risks
String ordering is used for `std-at-least-*`, which relies on the current `c++NN` naming scheme. Compiler probing can be expensive and misconfiguration of executor or clang-tidy paths silently disables expected features.

## Test/Build Signals
Signals appear as lit available features, compile/link command lines, and clang-tidy feature availability. Failures usually surface during lit configuration or as unsupported/miscompiled tests.
