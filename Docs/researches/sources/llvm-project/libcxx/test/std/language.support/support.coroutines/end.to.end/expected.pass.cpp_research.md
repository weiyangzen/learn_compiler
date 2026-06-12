# Research: sources/llvm-project/libcxx/test/std/language.support/support.coroutines/end.to.end/expected.pass.cpp

## Purpose
This file provides end-to-end coroutine coverage for the expected control sequence. The file records coroutine promise and awaiter events to assert that creation, suspension, resumption, return, and destruction happen in the required order.

## Important APIs/Data Structures
Important surfaced APIs and local structures include `std::coroutine_handle`, `std::suspend_never`, `co_await`, `co_return`, local `error_tag`, local `expected`, local `Data`, local `promise_type`.
The declared include surface is `<coroutine>`, `<cassert>`, `<memory>`, `"test_macros.h"`.

## Control Flow
The test is organized around `main`. `main` invokes the runtime/constexpr checks and returns zero after assertions pass.
Key checks are expressed through assertions or expected diagnostics such as `assert(f1_started && f1_resumed);`; `assert(c1.value() == 100);`; `assert(c1.error() == 0);`; `assert(f2_started && !f2_resumed);`.

## Dependencies
standard headers `<coroutine>`, `<cassert>`, `<memory>`; local test support `"test_macros.h"`

## Integration Points
Integrates with libc++ coroutine support tests for `<coroutine>`, covering both handle primitives and full coroutine lowering behavior expected by the standard library facade.

## Risks
Lit feature annotations narrow the configurations where the result is meaningful; changes to platform support may require revisiting those guards. Coroutine tests depend on compiler coroutine lowering as well as libc++ wrapper semantics, so failures may cross library/compiler boundaries.

## Test/Build Signals
compile-and-run pass test lit annotations: `// UNSUPPORTED: c++03, c++11, c++14, c++17` assertion/diagnostic signals: 6 checked lines, including `assert(f1_started && f1_resumed);` and `assert(c1.value() == 100);`
