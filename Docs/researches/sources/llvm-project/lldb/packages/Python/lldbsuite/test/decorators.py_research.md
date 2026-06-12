# Research: sources/llvm-project/lldb/packages/Python/lldbsuite/test/decorators.py

## Purpose
`decorators.py` defines the LLDB test-suite decorators that skip, expected-fail, categorize, or otherwise condition tests based on platform, compiler, architecture, debug-info variant, sanitizer state, build configuration, CPU features, and external tool support.

## Important APIs/Data Structures
Core helpers include `DecorateMode`, `no_match`, `_check_expected_version`, `_match_decorator_property`, `_compiler_supports`, `expectedFailureIf`, `skipTestIfFn`, `_xfailForVariant`, `_skipForVariant`, and `_decorateTest`. Public decorators include `expectedFailureAll`, `skipIf`, `skip`, `add_test_categories`, `unicode_test`, `no_debug_info_test`, platform-specific skip/xfail helpers, sanitizer and compiler-support helpers, build-config helpers, `skipUnlessFeature`, `skipIfBuildType`, `skipUnlessArm64eSupported`, `skipUnlessPackageAvailable`, and `skipUnlessTargetIsHost`.

## Control Flow
Most decorators create closures that compute a reason string at decoration time or test execution time. `_decorateTest` evaluates all specified conditions, builds a reason, and then routes to skip or xfail behavior. Variant decorators store predicates on function attributes for later expansion by the test factory. Several helpers run compiler probes or system commands before deciding.

## Dependencies
It imports standard modules for wrapping, version parsing, subprocesses, locale/platform checks, JSON, temp files, and unittest. It depends on `lldb`, global `configuration`, `test_categories`, `lldbtest_config`, `funcutils`, `temp_file`, `lldbplatform`, `lldbplatformutil`, and `CPUFeature`.

## Integration Points
This module is imported by many LLDB API tests and by `concurrent_base.py`. It integrates with `unittest`, LLDB SB APIs, test category validation, platform utility functions, test factory variant expansion, and global configuration established by `dotest.py`.

## Risks
Decorators can run at import time, so any expensive or environment-sensitive checks can affect discovery. Shell-based compiler probes require careful quoting. Skip/xfail condition semantics require all specified conditions to match; misuse can over-skip or under-skip. Global `lldb` state such as selected platform and remote platform must be initialized for some checks.

## Test/Build Signals
Signals include expected skip/xfail annotations in test output, variant-specific debug-info skips, successful compiler feature probes, and correct category tagging. Failures show as tests running on unsupported platforms, unexpected successes/failures, import-time errors, or `TypeError` from predicate arity.
