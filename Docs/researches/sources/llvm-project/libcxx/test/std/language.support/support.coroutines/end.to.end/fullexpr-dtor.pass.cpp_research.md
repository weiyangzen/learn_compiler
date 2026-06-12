# Research: sources/llvm-project/libcxx/test/std/language.support/support.coroutines/end.to.end/fullexpr-dtor.pass.cpp

## Purpose
This file provides end-to-end coroutine coverage for full-expression destruction. The test uses destructor side effects around await expressions to ensure temporaries live and die at the correct coroutine boundaries.

## Important APIs/Data Structures
Important surfaced APIs and local structures include `std::coroutine_handle`, `std::suspend_never`, `co_await`, `co_yield`, local `Noisy`, local `Bug`, local `coro2`, local `promise_type`.
The declared include surface is `<coroutine>`, `<cassert>`, `"test_macros.h"`.

## Control Flow
The test is organized around `reset`, `main`. `main` invokes the runtime/constexpr checks and returns zero after assertions pass.
Key checks are expressed through assertions or expected diagnostics such as `assert(alive == 0);`; `assert(alive == 1);`; `assert(ctor_called == 1);`; `assert(dtor_called == 0);`.

## Dependencies
standard headers `<coroutine>`, `<cassert>`; local test support `"test_macros.h"`

## Integration Points
Integrates with libc++ coroutine support tests for `<coroutine>`, covering both handle primitives and full coroutine lowering behavior expected by the standard library facade.

## Risks
Lit feature annotations narrow the configurations where the result is meaningful; changes to platform support may require revisiting those guards. Coroutine tests depend on compiler coroutine lowering as well as libc++ wrapper semantics, so failures may cross library/compiler boundaries.

## Test/Build Signals
compile-and-run pass test lit annotations: `// UNSUPPORTED: c++03, c++11, c++14, c++17` assertion/diagnostic signals: 24 checked lines, including `assert(alive == 0);` and `assert(alive == 1);`
