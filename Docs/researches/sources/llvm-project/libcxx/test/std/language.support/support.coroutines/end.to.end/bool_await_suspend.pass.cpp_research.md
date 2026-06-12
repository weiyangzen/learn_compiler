# Research: sources/llvm-project/libcxx/test/std/language.support/support.coroutines/end.to.end/bool_await_suspend.pass.cpp

## Purpose
This file provides end-to-end coroutine coverage for boolean `await_suspend`. The test uses awaiters returning `bool` from `await_suspend` to check whether execution suspends or continues according to the returned value.

## Important APIs/Data Structures
Important surfaced APIs and local structures include `std::coroutine_handle`, `std::suspend_never`, `co_await`, local `coro_t`, local `promise_type`, local `NoSuspend`, local `DoSuspend`.
The declared include surface is `<coroutine>`, `<cassert>`, `"test_macros.h"`.

## Control Flow
The test is organized around `main`. `main` invokes the runtime/constexpr checks and returns zero after assertions pass.
Key checks are expressed through assertions or expected diagnostics such as `assert(!f_started && !f_resumed && !g_started && !g_resumed);`; `assert(f_started && !f_resumed);`; `assert(f_started && !f_resumed);`; `assert(g_started && g_resumed);`.

## Dependencies
standard headers `<coroutine>`, `<cassert>`; local test support `"test_macros.h"`

## Integration Points
Integrates with libc++ coroutine support tests for `<coroutine>`, covering both handle primitives and full coroutine lowering behavior expected by the standard library facade.

## Risks
Lit feature annotations narrow the configurations where the result is meaningful; changes to platform support may require revisiting those guards. Coroutine tests depend on compiler coroutine lowering as well as libc++ wrapper semantics, so failures may cross library/compiler boundaries.

## Test/Build Signals
compile-and-run pass test lit annotations: `// UNSUPPORTED: c++03, c++11, c++14, c++17`; `// UNSUPPORTED: ubsan` assertion/diagnostic signals: 4 checked lines, including `assert(!f_started && !f_resumed && !g_started && !g_resumed);` and `assert(f_started && !f_resumed);`
