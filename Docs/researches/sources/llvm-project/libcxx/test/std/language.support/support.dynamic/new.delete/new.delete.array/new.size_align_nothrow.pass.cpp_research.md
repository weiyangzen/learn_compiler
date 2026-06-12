# Research: sources/llvm-project/libcxx/test/std/language.support/support.dynamic/new.delete/new.delete.array/new.size_align_nothrow.pass.cpp

## Purpose
This file provides coverage for array `new` using the nothrow allocation form, over-aligned allocation form. The file allocates objects through the selected global allocation overload, uses counters/handlers/lifetime helpers, and checks returned pointers, failure behavior, destruction, and replacement-overload selection as applicable.

## Important APIs/Data Structures
Important surfaced APIs and local structures include `std::align_val_t`, `std::set_new_handler`, `std::nothrow_t`, `std::nothrow`, `operator new`, `operator new[]`, `operator delete`, `operator delete[]`, `std::uintptr_t`.
The declared include surface is `<new>`, `<cstddef>`, `<cstdint>`, `<cassert>`, `<limits>`, `"test_macros.h"`, `"../types.h"`.

## Control Flow
The test is organized around `my_new_handler`, `main`. `main` invokes the runtime/constexpr checks and returns zero after assertions pass.
Key checks are expressed through assertions or expected diagnostics such as `assert(x != nullptr);`; `assert(reinterpret_cast<std::uintptr_t>(x) % alignment == 0);`; `assert(new_handler_called == 1);`; `assert(x == nullptr);`.

## Dependencies
standard headers `<new>`, `<cstddef>`, `<cstdint>`, `<cassert>`, `<limits>`; local test support `"test_macros.h"`, `"../types.h"`

## Integration Points
Integrates with libc++ dynamic memory support tests for `<new>`, replacement allocation hooks, exception types, alignment tags, and allocation failure policy.

## Risks
Lit feature annotations narrow the configurations where the result is meaningful; changes to platform support may require revisiting those guards. Replacement allocation tests are sensitive to compiler/runtime fallback behavior, sanitizer interception, and platform ABI rules.

## Test/Build Signals
compile-and-run pass test lit annotations: `// UNSUPPORTED: c++03, c++11, c++14`; `// UNSUPPORTED: sanitizer-new-delete`; `// XFAIL: target={{.+}}-zos{{.*}}` assertion/diagnostic signals: 12 checked lines, including `assert(x != nullptr);` and `assert(reinterpret_cast<std::uintptr_t>(x) % alignment == 0);`
