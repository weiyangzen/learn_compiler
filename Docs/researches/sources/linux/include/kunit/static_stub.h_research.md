# Research: sources/linux/include/kunit/static_stub.h

## Purpose
This header implements KUnit static stubbing: test-scoped redirection of functions that opt into a prologue macro. It allows KUnit tests to replace otherwise static or non-injectable behavior without affecting normal callers.

## Important APIs/Data Structures
The main macro is `KUNIT_STATIC_STUB_REDIRECT(real_fn_name, args...)`. Tests use `kunit_activate_static_stub()` and `kunit_deactivate_static_stub()`. The lower-level `__kunit_activate_static_stub()` stores the mapping after macro type checking.

## Control Flow
When KUnit is disabled, the redirect macro compiles to a no-op. When enabled, instrumented functions ask `kunit_get_current_test()` for the active test, query `kunit_hooks.get_static_stub_address()`, and immediately return the replacement result when a mapping exists. Activation validates that the real and replacement functions have compatible types.

## Dependencies
It depends on KUnit core/test-bug hooks, compiler type checking, task state, static branches, and the KUnit hook table.

## Integration Points
Production functions must explicitly place `KUNIT_STATIC_STUB_REDIRECT()` at their start. Tests activate replacements against the current `struct kunit`.

## Risks
Only functions with the redirect prologue can be stubbed. Replacement signatures must match. Returning from the macro means the real function body is skipped, so side effects before the macro would break expected stubbing.

## Test/Build Signals
KUnit-enabled builds should compile type-mismatched activations as errors. Functional tests should verify activation, deactivation, indirect calls, and no-op behavior when no current test is active.
