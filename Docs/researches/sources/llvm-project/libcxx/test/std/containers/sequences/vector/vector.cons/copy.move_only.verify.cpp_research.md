# Research: sources/llvm-project/libcxx/test/std/containers/sequences/vector/vector.cons/copy.move_only.verify.cpp

## Purpose
This file negative test for copying vectors of move-only elements. It is scoped to libc++ container conformance and focuses on the behavior implied by its directory and filename.

## Important APIs/Data Structures
Key APIs and data structures are `std::vector<MoveOnly>` copy construction and libc++ verify diagnostics.

## Control Flow
The test flow declares a copy construction attempt that must be rejected because `MoveOnly` is not copy constructible. The top-level `main` or consuming test invokes the helper/test cases, and failures surface through `assert`, compile-time assertions, or verify diagnostics.

## Dependencies
Depends on the libc++ `<vector>` implementation, the libc++ test harness macros, and local allocator/iterator/ASan helpers included by the test.

## Integration Points
Integrated through LLVM libc++ lit tests: the file exercises standard-library behavior directly and relies on local support headers for allocator models, iterator categories, assertions, and feature gates. Its results inform conformance for the specific container API named by the test path.

## Risks
Main risks covered or introduced here include accidentally permitting copy construction through relocation or unconstrained constructors; diagnostic expectations can drift with implementation wording.

## Test/Build Signals
This is a verify/negative compile test; the expected signal is compiler diagnostics rather than successful runtime execution. Lit gating: // UNSUPPORTED: c++03 && !stdlib=libc++.
