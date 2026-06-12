# Research: sources/llvm-project/libcxx/test/std/language.support/support.dynamic/new.delete/new.delete.single/delete_align_val_t_replace.pass.cpp

## Purpose
This file provides coverage for replacing aligned delete overloads in single-object allocation. The file defines replacement delete functions, allocates over-aligned objects/arrays, and asserts which unsized, nothrow, or aligned delete overload is selected.

## Important APIs/Data Structures
Important surfaced APIs and local structures include `std::align_val_t`, `std::nothrow_t`, `std::nothrow`, `operator new`, `operator delete`, local `alignas`.
The declared include surface is `<new>`, `<cstddef>`, `<cstdlib>`, `<cassert>`, `"test_macros.h"`.

## Control Flow
The test is organized around `reset`, `main`. `main` invokes the runtime/constexpr checks and returns zero after assertions pass.
Key checks are expressed through assertions or expected diagnostics such as `assert(s <= sizeof(DummyData));`; `assert(0 == unsized_delete_called);`; `assert(0 == unsized_delete_nothrow_called);`; `assert(0 == aligned_delete_called);`.

## Dependencies
standard headers `<new>`, `<cstddef>`, `<cstdlib>`, `<cassert>`; local test support `"test_macros.h"`

## Integration Points
Integrates with libc++ dynamic memory support tests for `<new>`, replacement allocation hooks, exception types, alignment tags, and allocation failure policy.

## Risks
Lit feature annotations narrow the configurations where the result is meaningful; changes to platform support may require revisiting those guards. Replacement allocation tests are sensitive to compiler/runtime fallback behavior, sanitizer interception, and platform ABI rules.

## Test/Build Signals
compile-and-run pass test lit annotations: `// UNSUPPORTED: sanitizer-new-delete, c++03, c++11, c++14`; `// XFAIL: target={{.+}}-zos{{.*}}` assertion/diagnostic signals: 13 checked lines, including `assert(s <= sizeof(DummyData));` and `assert(0 == unsized_delete_called);`
