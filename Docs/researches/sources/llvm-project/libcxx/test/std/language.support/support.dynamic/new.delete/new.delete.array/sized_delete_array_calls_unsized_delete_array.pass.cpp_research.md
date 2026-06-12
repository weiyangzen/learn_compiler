# Research: sources/llvm-project/libcxx/test/std/language.support/support.dynamic/new.delete/new.delete.array/sized_delete_array_calls_unsized_delete_array.pass.cpp

## Purpose
This file provides coverage that sized array delete falls back to unsized array delete when only unsized replacement is provided. Replacement counters distinguish unsized and nothrow array delete; the test deletes an array and verifies the unsized path was called.

## Important APIs/Data Structures
Important surfaced APIs and local structures include `std::nothrow_t`, `std::nothrow`, `operator delete`, `operator delete[]`, local `A`, local `with`, local `type`.
The declared include surface is `<new>`, `<cstddef>`, `<cstdlib>`, `<cassert>`, `"test_macros.h"`.

## Control Flow
The test is organized around `main`. `main` invokes the runtime/constexpr checks and returns zero after assertions pass.
Key checks are expressed through assertions or expected diagnostics such as `assert(0 == delete_called);`; `assert(0 == delete_nothrow_called);`; `assert(1 == delete_called);`; `assert(0 == delete_nothrow_called);`.

## Dependencies
standard headers `<new>`, `<cstddef>`, `<cstdlib>`, `<cassert>`; local test support `"test_macros.h"`

## Integration Points
Integrates with libc++ dynamic memory support tests for `<new>`, replacement allocation hooks, exception types, alignment tags, and allocation failure policy.

## Risks
Lit feature annotations narrow the configurations where the result is meaningful; changes to platform support may require revisiting those guards. Replacement allocation tests are sensitive to compiler/runtime fallback behavior, sanitizer interception, and platform ABI rules.

## Test/Build Signals
compile-and-run pass test lit annotations: `// UNSUPPORTED: sanitizer-new-delete` assertion/diagnostic signals: 4 checked lines, including `assert(0 == delete_called);` and `assert(0 == delete_nothrow_called);`
