# Research: sources/llvm-project/libcxx/test/std/language.support/support.dynamic/new.delete/new.delete.array/new.size_align_nothrow.replace.indirect.pass.cpp

## Purpose
This file provides coverage for array `new` using the indirect replacement overload path, nothrow allocation form, over-aligned allocation form. The file allocates objects through the selected global allocation overload, uses counters/handlers/lifetime helpers, and checks returned pointers, failure behavior, destruction, and replacement-overload selection as applicable.

## Important APIs/Data Structures
Important surfaced APIs and local structures include `std::align_val_t`, `std::nothrow_t`, `std::nothrow`, `operator new`, `operator new[]`, `operator delete`, `operator delete[]`.
The declared include surface is `<new>`, `<cstddef>`, `<cstdlib>`, `<cassert>`, `<limits>`, `"test_macros.h"`, `"../types.h"`.

## Control Flow
The test is organized around `main`. `main` invokes the runtime/constexpr checks and returns zero after assertions pass.
Key checks are expressed through assertions or expected diagnostics such as `assert(s <= sizeof(DummyData));`; `assert(static_cast<std::size_t>(a) == alignof(OverAligned));`; `ASSERT_WITH_OPERATOR_NEW_FALLBACKS(static_cast<void*>(x) == DummyData);`; `ASSERT_WITH_OPERATOR_NEW_FALLBACKS(new_called == 1);`.

## Dependencies
standard headers `<new>`, `<cstddef>`, `<cstdlib>`, `<cassert>`, `<limits>`; local test support `"test_macros.h"`, `"../types.h"`

## Integration Points
Integrates with libc++ dynamic memory support tests for `<new>`, replacement allocation hooks, exception types, alignment tags, and allocation failure policy.

## Risks
Lit feature annotations narrow the configurations where the result is meaningful; changes to platform support may require revisiting those guards. Replacement allocation tests are sensitive to compiler/runtime fallback behavior, sanitizer interception, and platform ABI rules.

## Test/Build Signals
compile-and-run pass test lit annotations: `// XFAIL: no-exceptions`; `// UNSUPPORTED: c++03, c++11, c++14`; `// UNSUPPORTED: sanitizer-new-delete`; `// XFAIL: LIBCXX-AIX-FIXME`; `// XFAIL: target={{.+}}-zos{{.*}}` assertion/diagnostic signals: 11 checked lines, including `assert(s <= sizeof(DummyData));` and `assert(static_cast<std::size_t>(a) == alignof(OverAligned));`
