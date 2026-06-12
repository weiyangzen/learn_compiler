# Research: sources/llvm-project/libcxx/test/std/language.support/support.coroutines/end.to.end/generator.pass.cpp

## Purpose
This file provides end-to-end generator coroutine coverage. The file implements a small generator and validates `co_yield` progression, promise storage, handle resumption, and cleanup across produced values.

## Important APIs/Data Structures
Important surfaced APIs and local structures include `std::coroutine_handle`, `std::suspend_always`, `co_yield`, local `generator`, local `promise_type`, local `iterator`, local `minig`, local `test_count`, local `test_range`, local `test_mini_generator`.
The declared include surface is `<coroutine>`, `<vector>`, `<cassert>`, `"test_macros.h"`.

## Control Flow
The test is organized around `test_count`, `test_range`, `test_mini_generator`, `main`. `main` invokes the runtime/constexpr checks and returns zero after assertions pass.
Key checks are expressed through assertions or expected diagnostics such as `assert(expect == got);`; `assert(sum == 190);`; `assert(sum == 10);`.

## Dependencies
standard headers `<coroutine>`, `<vector>`, `<cassert>`; local test support `"test_macros.h"`

## Integration Points
Integrates with libc++ coroutine support tests for `<coroutine>`, covering both handle primitives and full coroutine lowering behavior expected by the standard library facade.

## Risks
Lit feature annotations narrow the configurations where the result is meaningful; changes to platform support may require revisiting those guards. Coroutine tests depend on compiler coroutine lowering as well as libc++ wrapper semantics, so failures may cross library/compiler boundaries.

## Test/Build Signals
compile-and-run pass test lit annotations: `// UNSUPPORTED: c++03, c++11, c++14, c++17`; `// UNSUPPORTED: ubsan` assertion/diagnostic signals: 3 checked lines, including `assert(expect == got);` and `assert(sum == 190);`
