# Research: sources/gcc/libsanitizer/include/sanitizer/lsan_interface.h

## Purpose
This header defines the public control surface for LeakSanitizer (LSan). It lets user code suppress intentional leaks, register extra root memory ranges, trigger leak checks on demand, and optionally provide default configuration hooks. The file is small but important because it is the supported way for application code and embedders to influence LSan behavior without reaching into runtime internals.

## Important APIs/Data Structures
The core APIs fall into four groups:

- Leak-check scope control: `__lsan_disable()` and `__lsan_enable()` mark allocations performed in that dynamic scope as non-leaks. The header notes these calls may be nested.
- Object and root suppression: `__lsan_ignore_object(const void *p)` exempts the heap object containing `p`, while `__lsan_register_root_region(const void *p, size_t size)` and `__lsan_unregister_root_region(const void *p, size_t size)` extend the set of memory regions scanned for live pointers.
- Leak-check execution: `__lsan_do_leak_check()` performs the one-shot fatal-style leak check, and `__lsan_do_recoverable_leak_check()` performs a repeatable non-fatal check that returns a status code.
- User-supplied configuration hooks: `__lsan_is_turned_off()`, `__lsan_default_options()`, and `__lsan_default_suppressions()`.

The only explicit C++ data structure is `__lsan::ScopedDisabler`, an RAII helper whose constructor calls `__lsan_disable()` and destructor calls `__lsan_enable()`. That class is the header’s primary convenience abstraction for exception-safe or early-return-safe suppression.

## Control Flow
The header defines no leak-detection algorithm, but it does encode key lifecycle rules:
1. Suppression scopes begin with `__lsan_disable()` and end with `__lsan_enable()`, and nesting is allowed.
2. Root regions must be unregistered with the exact same pointer and size used for registration.
3. `__lsan_do_leak_check()` moves the default end-of-process leak check to the first explicit call site and makes later calls inert.
4. `__lsan_do_recoverable_leak_check()` can be called repeatedly and does not alter end-of-process behavior.

In C++ callers, `ScopedDisabler` wraps that flow automatically around lexical scope boundaries.

## Dependencies
This header includes `<sanitizer/common_interface_defs.h>`, which supplies shared sanitizer ABI definitions such as `SANITIZER_CDECL` and standard types. It depends on the LSan runtime to provide implementations for all declared functions and to consult the optional user-defined callbacks if they are present at link time.

## Integration Points
This interface integrates with application code in several places:
- Custom startup or shutdown logic can call `__lsan_do_leak_check()` early to avoid noise from teardown-only allocations.
- Memory managers or VM-heavy code can register mapped regions as root regions so LSan scans them for reachable pointers.
- Test code can use `__lsan_do_recoverable_leak_check()` to assert leak cleanliness without terminating the process.
- Libraries or binaries can provide `__lsan_default_options()` and `__lsan_default_suppressions()` to centralize runtime configuration.
- C++ code can use `__lsan::ScopedDisabler` to suppress expected leaks in a structured way.

## Risks
Misuse mainly comes from lifecycle mismatches. Unbalanced disable/enable calls can hide real leaks for too long. Incorrect unregister arguments can leave root-region registration state inconsistent. Overuse of `__lsan_ignore_object()` or broad root registration can mask real leaks by making too much memory appear reachable.

The header also warns that root-region scanning is not optimized for performance and is intended for a small number of mostly static regions. That is a practical risk for code that tries to register many dynamic mappings.

The optional `__lsan_is_turned_off()` hook is constrained to a constant return value; anything more dynamic is explicitly unsupported, so attempts to use it as runtime policy logic are risky.

## Test/Build Signals
Build quality signals are straightforward:
- The header supports both C and C++ consumers through `extern "C"` and the optional C++ RAII wrapper.
- Successful linkage requires the LSan runtime, except for optional user-provided hooks which may be absent.
- The comments define important behavioral contracts that tests should exercise, especially nested disable scopes, root-region exact-match unregistering, one-shot semantics of `__lsan_do_leak_check()`, and repeatability of `__lsan_do_recoverable_leak_check()`.

There is no inline logic besides `ScopedDisabler`, so most validation belongs in integration tests that link against LSan and verify process-exit and recoverable-check behavior.
