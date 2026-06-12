# Research: sources/llvm-project/libcxx/test/std/language.support/support.dynamic/new.delete/new.delete.array/new.size_align_nothrow.except.pass.cpp

## Purpose
This file provides coverage for array `new` using the nothrow allocation form, over-aligned allocation form, exception/failure behavior. The file allocates objects through the selected global allocation overload, uses counters/handlers/lifetime helpers, and checks returned pointers, failure behavior, destruction, and replacement-overload selection as applicable.

## Important APIs/Data Structures
Important surfaced APIs and local structures include `std::align_val_t`, `std::bad_alloc`, `std::set_new_handler`, `std::nothrow`, `operator new`, `operator new[]`, local `construction_key`, local `my_bad_alloc`.
The declared include surface is `<new>`, `<cassert>`, `<limits>`, `<cstdlib>`.

## Control Flow
The test is organized around `my_new_handler`, `main`. `main` invokes the runtime/constexpr checks and returns zero after assertions pass.
Key checks are expressed through assertions or expected diagnostics such as `assert(x == NULL);`; `assert(new_handler_called == 1);`; `assert(e.self == &e);`; `assert(false);`.

## Dependencies
standard headers `<new>`, `<cassert>`, `<limits>`, `<cstdlib>`

## Integration Points
Integrates with libc++ dynamic memory support tests for `<new>`, replacement allocation hooks, exception types, alignment tags, and allocation failure policy.

## Risks
Lit feature annotations narrow the configurations where the result is meaningful; changes to platform support may require revisiting those guards. Replacement allocation tests are sensitive to compiler/runtime fallback behavior, sanitizer interception, and platform ABI rules.

## Test/Build Signals
compile-and-run pass test lit annotations: `// UNSUPPORTED: no-exceptions`; `// UNSUPPORTED: sanitizer-new-delete`; `// XFAIL: target={{.+}}-zos{{.*}}` assertion/diagnostic signals: 4 checked lines, including `assert(x == NULL);` and `assert(new_handler_called == 1);`
