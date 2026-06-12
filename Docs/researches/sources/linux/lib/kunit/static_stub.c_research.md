# Research: sources/linux/lib/kunit/static_stub.c

## Purpose
This file implements KUnit static stubbing, where instrumented functions can redirect to test-provided replacements while a KUnit test is active.

## Important APIs/Data Structures
- `struct kunit_static_stub_ctx` records the real function address and replacement address.
- `__kunit_get_static_stub_address_impl()` looks up an active replacement for a real function.
- `__kunit_activate_static_stub()` installs or updates a stub resource; `kunit_deactivate_static_stub()` removes it.
- `__kunit_static_stub_resource_match()` identifies resources owned by this mechanism.

## Control Flow
- Activation asserts a non-null real function, treats a null replacement as deactivation, then updates an existing resource or allocates a new one.
- Lookup finds a matching resource by real function address, copies the replacement address, and releases the find reference.
- Deactivation asserts that the stub exists, removes it from the test resource list, and drops both list and find references so cleanup frees the context.
- The actual call-site redirection is performed by macros/hooks outside this file that call the lookup helper.

## Dependencies
- Includes KUnit test/static-stub headers and local `hooks-impl.h`.
- Depends on KUnit resource allocation, assertion macros, and slab allocation.

## Integration Points
- Used by tests that need to override static or otherwise hard-to-inject functions without global state lasting beyond one test.
- Integrated with KUnit hooks so `KUNIT_STATIC_STUB_REDIRECT` can query the currently active test and replacement.

## Risks
- Address identity is the resource key, so wrappers or duplicate function aliases can miss the intended stub.
- Failed activation uses KUnit assertions rather than recoverable error returns.
- Stubs are per-test resources; using them outside a valid KUnit context can fail or silently skip redirection depending on hook state.

## Test/Build Signals
- Build signal: `static_stub.c` links with KUnit hook implementation.
- Runtime signal: static-stub cases in `kunit-test.c` can activate, update, call through, and deactivate replacements.
