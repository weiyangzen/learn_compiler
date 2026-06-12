# Research: sources/llvm-project/libcxx/test/std/input.output/iostreams.base/std.ios.manip/error.reporting/iostream_category.pass.cpp

## Purpose
This test verifies `std::iostream_category()` returns an error category whose name is `iostream`, including during static destruction. The static object case guards against lifetime and initialization-order regressions in the category singleton.

## Important APIs/Data Structures
- `std::iostream_category()` is the API under test.
- `std::error_category::name()` supplies the observable category identity.
- `StaticInit` stores a category pointer and checks it in its destructor.
- In-file synopsis/comments identify: `<ios>`; `const error_category& iostream_category();`.
- Local helper data structures/classes: `StaticInit`.

## Control Flow
- A block in `main` obtains the category and checks `name()`.
- `main` then stores the category address in a static object and checks the name again.
- After `main` returns, `StaticInit::~StaticInit` reads the same category and asserts the name remains valid.

## Dependencies
- Uses `<ios>` for the iostream error category API.
- Uses `<string>` for copying the category name into a stable object.
- Uses `<cassert>` and `test_macros.h` for assertions and harness conventions.
- Direct includes in this file: `<ios>`, `<cassert>`, `<string>`, `"test_macros.h"`.

## Integration Points
- Exercises the `<ios>` error-reporting integration with `<system_error>` category semantics.
- Specifically protects libc++ static lifetime behavior referenced by the in-file D65667 note.

## Risks
- A category implemented with unsafe static teardown can pass during `main` but fail during static destruction.
- Returning an incorrectly named category breaks portable comparison and diagnostics for `io_errc`.

## Test/Build Signals
- 3 runtime assert checks
- A passing run requires both runtime and static-destruction assertions to hold.
