# Research: sources/llvm-project/libcxx/test/std/language.support/support.dynamic/new.delete/new.delete.array/new.size_nothrow.replace.indirect.pass.cpp

## Purpose
This file provides coverage for array `new` using the indirect replacement overload path, nothrow allocation form. The file allocates objects through the selected global allocation overload, uses counters/handlers/lifetime helpers, and checks returned pointers, failure behavior, destruction, and replacement-overload selection as applicable.

## Important APIs/Data Structures
Important surfaced APIs and local structures include `std::bad_alloc`, `std::nothrow_t`, `std::nothrow`, `operator new`, `operator new[]`, `operator delete`.
The declared include surface is `<new>`, `<cstddef>`, `<cstdlib>`, `<cassert>`, `"test_macros.h"`.

## Control Flow
The test is organized around `main`. `main` invokes the runtime/constexpr checks and returns zero after assertions pass.
Key checks are expressed through assertions or expected diagnostics such as `std::abort(); // placate MSVC's unchecked malloc warning (assert() won't silence it)`; `assert(x != nullptr);`; `ASSERT_WITH_OPERATOR_NEW_FALLBACKS(new_called == 1);`; `ASSERT_WITH_OPERATOR_NEW_FALLBACKS(delete_called == 1);`.

## Dependencies
standard headers `<new>`, `<cstddef>`, `<cstdlib>`, `<cassert>`; local test support `"test_macros.h"`

## Integration Points
Integrates with libc++ dynamic memory support tests for `<new>`, replacement allocation hooks, exception types, alignment tags, and allocation failure policy.

## Risks
Lit feature annotations narrow the configurations where the result is meaningful; changes to platform support may require revisiting those guards. Replacement allocation tests are sensitive to compiler/runtime fallback behavior, sanitizer interception, and platform ABI rules.

## Test/Build Signals
compile-and-run pass test lit annotations: `// XFAIL: no-exceptions`; `// UNSUPPORTED: sanitizer-new-delete`; `// XFAIL: libcpp-no-vcruntime`; `// XFAIL: LIBCXX-AIX-FIXME`; `// UNSUPPORTED: target={{.+}}-windows-msvc` assertion/diagnostic signals: 4 checked lines, including `std::abort(); // placate MSVC's unchecked malloc warning (assert() won't silence it)` and `assert(x != nullptr);`
