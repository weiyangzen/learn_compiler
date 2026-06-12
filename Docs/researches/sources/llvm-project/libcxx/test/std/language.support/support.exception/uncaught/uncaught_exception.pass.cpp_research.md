# Research: sources/llvm-project/libcxx/test/std/language.support/support.exception/uncaught/uncaught_exception.pass.cpp

## purpose
- Validates removed/deprecated `std::uncaught_exception` behavior under libc++ opt-in macros during stack unwinding.

## important APIs/data structures
- Standard APIs used directly: `uncaught_exception`.
- Local helper types/data structures: `A`, `B`.
- Included headers and harness files: `<exception>`, `<cassert>`, `"test_macros.h"`.

## control flow
- `main` executes the conformance scenario with 0 `static_assert` checks, 5 runtime assertions, 1 throw sites, and 1 catch handlers.
- The path returns zero only after all assertions and expected exception transitions succeed.

## dependencies
- Direct dependencies are `<exception>`, `<cassert>`, `"test_macros.h"`.
- Uses libc++ `test_macros.h` for dialect, ABI, feature, exception, or platform guards.
- Lit/test directives: `UNSUPPORTED: no-exceptions`; `ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_ENABLE_CXX20_REMOVED_UNCAUGHT_EXCEPTION`; `ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_DISABLE_DEPRECATION_WARNINGS`.

## integration points
- Integrates with libc++ exception support tests and the lit `no-exceptions` configuration where applicable.
- ABI-sensitive behavior is coordinated through harness macros such as Microsoft ABI guards when present.

## risks
- Exception object lifetime, `exception_ptr` identity, and moved-from state are ABI-sensitive.
- Terminate-handler tests can exit or abort if the intended handler path is not installed correctly.

## test/build signals
- Expected signal is compile/run success with 0 `static_assert` checks and 5 runtime assertions.
- Build matrix constraints: `UNSUPPORTED: no-exceptions`; `ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_ENABLE_CXX20_REMOVED_UNCAUGHT_EXCEPTION`; `ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_DISABLE_DEPRECATION_WARNINGS`.
