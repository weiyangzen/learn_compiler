# Research: sources/llvm-project/libcxx/test/std/language.support/support.exception/propagation/current_exception.pass.cpp

## purpose
- Stress-tests `std::current_exception` for empty state, catch-by-reference/value, nested rethrow, identity, and exception-object lifetime behavior.

## important APIs/data structures
- Standard APIs used directly: `current_exception`, `exception_ptr`.
- Local helper types/data structures: `A`.
- Included headers and harness files: `<exception>`, `<cassert>`, `"test_macros.h"`.

## control flow
- `main` executes the conformance scenario with 0 `static_assert` checks, 89 runtime assertions, 16 throw sites, and 16 catch handlers.
- The path returns zero only after all assertions and expected exception transitions succeed.

## dependencies
- Direct dependencies are `<exception>`, `<cassert>`, `"test_macros.h"`.
- Uses libc++ `test_macros.h` for dialect, ABI, feature, exception, or platform guards.
- Lit/test directives: `XFAIL: msvc`; `UNSUPPORTED: no-exceptions`.

## integration points
- Integrates with libc++ exception support tests and the lit `no-exceptions` configuration where applicable.
- ABI-sensitive behavior is coordinated through harness macros such as Microsoft ABI guards when present.

## risks
- Exception object lifetime, `exception_ptr` identity, and moved-from state are ABI-sensitive.
- Terminate-handler tests can exit or abort if the intended handler path is not installed correctly.

## test/build signals
- Expected signal is compile/run success with 0 `static_assert` checks and 89 runtime assertions.
- Build matrix constraints: `XFAIL: msvc`; `UNSUPPORTED: no-exceptions`.
