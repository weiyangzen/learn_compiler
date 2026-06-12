# Research: sources/llvm-project/libcxx/test/std/language.support/support.coroutines/coroutine.handle/coroutine.handle.prom/promise.pass.cpp

## Purpose
This file provides coverage for `coroutine_handle::promise`. A local coroutine promise obtains handles through `from_promise` and checks that `promise()` returns the original promise object with the expected reference type.

## Important APIs/Data Structures
Important surfaced APIs and local structures include `std::coroutine_handle`, `std::suspend_never`, `co_await`, local `coroutine_handle`, local `MyCoro`, local `promise_type`, local `Promise`, local `CH`, local `CCH`.
The declared include surface is `<coroutine>`, `<type_traits>`, `<memory>`, `<utility>`, `<cstdint>`, `<cassert>`, `"test_macros.h"`.

## Control Flow
The test is organized around `do_test`, `main`. `main` invokes the runtime/constexpr checks and returns zero after assertions pass.
Key checks are expressed through assertions or expected diagnostics such as `assert(&h.promise() == this);`; `assert(&h2.promise() == this);`; `assert(&h3.promise() == this);`; `assert(h.address() == h2.address());`.

## Dependencies
standard headers `<coroutine>`, `<type_traits>`, `<memory>`, `<utility>`, `<cstdint>`, `<cassert>`; local test support `"test_macros.h"`

## Integration Points
Integrates with libc++ coroutine support tests for `<coroutine>`, covering both handle primitives and full coroutine lowering behavior expected by the standard library facade.

## Risks
Lit feature annotations narrow the configurations where the result is meaningful; changes to platform support may require revisiting those guards. Coroutine tests depend on compiler coroutine lowering as well as libc++ wrapper semantics, so failures may cross library/compiler boundaries.

## Test/Build Signals
compile-and-run pass test lit annotations: `// UNSUPPORTED: c++03, c++11, c++14, c++17` assertion/diagnostic signals: 9 checked lines, including `assert(&h.promise() == this);` and `assert(&h2.promise() == this);`
