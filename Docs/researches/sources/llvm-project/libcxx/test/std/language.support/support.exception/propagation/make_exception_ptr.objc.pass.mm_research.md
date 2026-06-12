# Research: sources/llvm-project/libcxx/test/std/language.support/support.exception/propagation/make_exception_ptr.objc.pass.mm

## purpose
- Objective-C++ regression test ensuring `std::make_exception_ptr` can capture an Objective-C object and rethrow it catchable by Objective-C pointer type.

## important APIs/data structures
- Standard APIs used directly: `exception_ptr`, `make_exception_ptr`, `rethrow_exception`.
- Included headers and harness files: `<cassert>`, `<exception>`, `<Foundation/Foundation.h>`.

## control flow
- `main` executes the conformance scenario with 0 `static_assert` checks, 1 runtime assertions, 0 throw sites, and 2 catch handlers.
- The path returns zero only after all assertions and expected exception transitions succeed.

## dependencies
- Direct dependencies are `<cassert>`, `<exception>`, `<Foundation/Foundation.h>`.
- Lit/test directives: `UNSUPPORTED: no-exceptions`; `UNSUPPORTED: c++03`; `REQUIRES: has-fobjc-arc && darwin`; `ADDITIONAL_COMPILE_FLAGS: -fobjc-arc -fno-modules`.

## integration points
- Integrates with libc++ exception support tests and the lit `no-exceptions` configuration where applicable.
- ABI-sensitive behavior is coordinated through harness macros such as Microsoft ABI guards when present.

## risks
- Exception object lifetime, `exception_ptr` identity, and moved-from state are ABI-sensitive.
- Terminate-handler tests can exit or abort if the intended handler path is not installed correctly.

## test/build signals
- Expected signal is compile/run success with 0 `static_assert` checks and 1 runtime assertions.
- Build matrix constraints: `UNSUPPORTED: no-exceptions`; `UNSUPPORTED: c++03`; `REQUIRES: has-fobjc-arc && darwin`; `ADDITIONAL_COMPILE_FLAGS: -fobjc-arc -fno-modules`.
