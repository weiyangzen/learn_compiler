# Research: sources/llvm-project/libcxx/test/std/language.support/support.coroutines/coroutine.handle/coroutine.handle.compare/less_comp.pass.cpp

## Purpose
This file provides coverage for relational comparison on `std::coroutine_handle`. The test compares handles backed by different addresses and expects ordering operators to mirror pointer ordering with boolean, noexcept results.

## Important APIs/Data Structures
Important surfaced APIs and local structures include `std::coroutine_handle`, local `coroutine_handle`, local `Promise`, local `C`.
The declared include surface is `<coroutine>`, `<type_traits>`, `<utility>`, `<cstdint>`, `<cassert>`, `"test_macros.h"`.

## Control Flow
The test is organized around `do_test`, `main`. `main` invokes the runtime/constexpr checks and returns zero after assertions pass.
Key checks are expressed through assertions or expected diagnostics such as `assert((LHS < RHS) == (LHSVal < RHSVal));`; `assert((RHS < LHS) == (RHSVal < LHSVal));`; `assert((LHS > RHS) == (LHSVal > RHSVal));`; `assert((RHS > LHS) == (RHSVal > LHSVal));`.

## Dependencies
standard headers `<coroutine>`, `<type_traits>`, `<utility>`, `<cstdint>`, `<cassert>`; local test support `"test_macros.h"`

## Integration Points
Integrates with libc++ coroutine support tests for `<coroutine>`, covering both handle primitives and full coroutine lowering behavior expected by the standard library facade.

## Risks
Lit feature annotations narrow the configurations where the result is meaningful; changes to platform support may require revisiting those guards. Coroutine tests depend on compiler coroutine lowering as well as libc++ wrapper semantics, so failures may cross library/compiler boundaries.

## Test/Build Signals
compile-and-run pass test lit annotations: `// UNSUPPORTED: c++03, c++11, c++14, c++17` assertion/diagnostic signals: 16 checked lines, including `assert((LHS < RHS) == (LHSVal < RHSVal));` and `assert((RHS < LHS) == (RHSVal < LHSVal));`
