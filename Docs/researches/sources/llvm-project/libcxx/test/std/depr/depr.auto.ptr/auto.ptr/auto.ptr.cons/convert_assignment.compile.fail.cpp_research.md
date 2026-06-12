# Research: sources/llvm-project/libcxx/test/std/depr/depr.auto.ptr/auto.ptr/auto.ptr.cons/convert_assignment.compile.fail.cpp

## Purpose
This negative compile test documents a negative libc++ conformance case for deprecated std::auto_ptr. It checks the `convert_assignment` constructor, assignment, conversion, or member operation for legacy ownership-transfer behavior; success is compiler or clang-verify rejection rather than executing `main`.

## Important APIs/Data Structures
- Commented synopsis/API under test: `<memory>`.
- Important visible symbols/data structures include `std::auto_ptr`, `auto_ptr`, `Y`, `assert / NDEBUG behavior`.
- Local helper/test functions include `test`.
- Representative checks include `A::count == 2`.

## Control Flow
The source intentionally forms an invalid legacy API use. The test passes when compilation fails in the configured language mode, so runtime control flow is irrelevant.

## Dependencies
The file depends on standard/library headers `<memory>`, `<cassert>` and local test support headers `"../AB.h"`.

## Integration Points
Integrated into libc++ `test/std` under `depr/depr.auto.ptr/auto.ptr/auto.ptr.cons`. The suffix (`pass`, `compile.pass`, `verify`, or `compile.fail`) defines whether lit runs the binary, only compiles it, verifies diagnostics, or expects compilation failure.

## Risks
`auto_ptr` copy-like operations transfer ownership, so regressions can leak, double-delete, or leave source pointers unexpectedly live. Diagnostic tests can become stale if wording, availability macros, or standard-mode gates change.

## Test/Build Signals
Lit annotations: `ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_DISABLE_DEPRECATION_WARNINGS`. Success means the compiler rejects the source as expected. The source includes runtime `assert` coverage.
