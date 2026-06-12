# Research: sources/llvm-project/libcxx/test/std/language.support/support.exception/propagation/exception_ptr_move_assignment.pass.cpp

## purpose
- Exercises move assignment of `std::exception_ptr` and verifies the moved-to pointer still rethrows the stored exception.

## important APIs/data structures
- Standard APIs used directly: `exception_ptr`, `make_exception_ptr`, `move`, `rethrow_exception`.
- Included headers and harness files: `<exception>`, `<utility>`, `<cassert>`, `"test_macros.h"`.

## control flow
- `main` executes the conformance scenario with 0 `static_assert` checks, 5 runtime assertions, 0 throw sites, and 1 catch handlers.
- The path returns zero only after all assertions and expected exception transitions succeed.

## dependencies
- Direct dependencies are `<exception>`, `<utility>`, `<cassert>`, `"test_macros.h"`.
- Uses libc++ `test_macros.h` for dialect, ABI, feature, exception, or platform guards.
- Lit/test directives: `UNSUPPORTED: no-exceptions, c++03`.

## integration points
- Integrates with libc++ exception support tests and the lit `no-exceptions` configuration where applicable.
- ABI-sensitive behavior is coordinated through harness macros such as Microsoft ABI guards when present.

## risks
- Exception object lifetime, `exception_ptr` identity, and moved-from state are ABI-sensitive.
- Terminate-handler tests can exit or abort if the intended handler path is not installed correctly.

## test/build signals
- Expected signal is compile/run success with 0 `static_assert` checks and 5 runtime assertions.
- Build matrix constraints: `UNSUPPORTED: no-exceptions, c++03`.
