# Research: sources/llvm-project/libcxx/test/std/language.support/support.dynamic/new.delete/new.delete.placement/new_array.pass.cpp

## Purpose
This file provides coverage for placement array-new overloads. The file checks direct placement `operator new[]` calls and constructs an array in supplied storage, verifying returned address range and constructor count.

## Important APIs/Data Structures
Important surfaced APIs and local structures include `operator new`, `operator new[]`, `operator delete`, `operator delete[]`, local `A`, local `test_direct_call`.
The declared include surface is `<new>`, `<cassert>`, `<cstddef>`, `"test_macros.h"`.

## Control Flow
The test is organized around `main`. `main` invokes the runtime/constexpr checks and returns zero after assertions pass.
Key checks are expressed through assertions or expected diagnostics such as `assert(::operator new[](sizeof(int), &A_constructed) == &A_constructed);`; `assert(::operator new[](1, &ch) == &ch);`; `assert(ch == '*');`; `static_assert((test_direct_call(), true));`.

## Dependencies
standard headers `<new>`, `<cassert>`, `<cstddef>`; local test support `"test_macros.h"`

## Integration Points
Integrates with libc++ dynamic memory support tests for `<new>`, replacement allocation hooks, exception types, alignment tags, and allocation failure policy.

## Risks
Replacement allocation tests are sensitive to compiler/runtime fallback behavior, sanitizer interception, and platform ABI rules.

## Test/Build Signals
compile-and-run pass test assertion/diagnostic signals: 7 checked lines, including `assert(::operator new[](sizeof(int), &A_constructed) == &A_constructed);` and `assert(::operator new[](1, &ch) == &ch);`
