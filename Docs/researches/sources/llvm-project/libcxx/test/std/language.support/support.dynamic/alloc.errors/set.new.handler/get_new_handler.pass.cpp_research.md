# Research: sources/llvm-project/libcxx/test/std/language.support/support.dynamic/alloc.errors/set.new.handler/get_new_handler.pass.cpp

## Purpose
This file provides coverage for the `std::new_handler` typedef. The file verifies that new-handler declarations and assignments match the standard function-pointer API for allocation failure callbacks.

## Important APIs/Data Structures
Important surfaced APIs and local structures include `std::get_new_handler`, `std::set_new_handler`.
The declared include surface is `<new>`, `<cassert>`, `"test_macros.h"`.

## Control Flow
The test is organized around `f1`. `main` invokes the runtime/constexpr checks and returns zero after assertions pass.
Key checks are expressed through assertions or expected diagnostics such as `assert(std::get_new_handler() == 0);`; `assert(std::get_new_handler() == f1);`; `assert(std::get_new_handler() == f2);`.

## Dependencies
standard headers `<new>`, `<cassert>`; local test support `"test_macros.h"`

## Integration Points
Integrates with libc++ dynamic memory support tests for `<new>`, replacement allocation hooks, exception types, alignment tags, and allocation failure policy.

## Risks
Lit feature annotations narrow the configurations where the result is meaningful; changes to platform support may require revisiting those guards.

## Test/Build Signals
compile-and-run pass test lit annotations: `// XFAIL: msvc && stdlib=libc++` assertion/diagnostic signals: 3 checked lines, including `assert(std::get_new_handler() == 0);` and `assert(std::get_new_handler() == f1);`
