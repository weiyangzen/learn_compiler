# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/priority.queue/priqueue.cons/deduct.verify.cpp

## Purpose
This negative verify test covers class template argument deduction for std::priority_queue. The in-file standard synopsis/comment points at: `<queue>`; `UNSUPPORTED: c++03, c++11, c++14`.

## Important APIs/Data Structures
Documented API under test: `<queue>`; `UNSUPPORTED: c++03, c++11, c++14`. Important symbols and fixtures appearing in the file: `std::priority_queue`, `std::greater`, `std::deque`, `std::allocator`. The underlying data structure is the priority-queue adaptor over a sequence container, with comparator-controlled heap semantics.

## Control Flow
The file is compiled by lit as a negative test. Its control flow is intentionally minimal; invalid declarations or calls are placed in reachable code or at namespace scope so diagnostics can be matched.

## Dependencies
Standard/library includes: `queue`, `deque`, `iterator`, `cassert`, `cstddef`.

## Integration Points
Integrated into the libc++ `test/std/containers` lit tree; the path mirrors the C++ standard clause being exercised.

## Risks
Priority-queue tests are sensitive to heap ordering and comparator preservation; a container can hold the right elements while violating heap invariants or top ordering. Allocator-aware overloads can regress through incorrect allocator propagation, wrong selected constructor, or missing `uses_allocator` participation. CTAD coverage can be brittle because small overload-set changes may pick a different guide or turn intended ill-formed cases into valid ones. Negative tests must keep diagnostics stable enough for lit while still checking the intended constraint instead of an incidental parse error.

## Test/Build Signals
File suffix marks this as a negative verify test. Lit annotations: UNSUPPORTED: c++03, c++11, c++14. Diagnostic expectations are embedded as 5 `expected-error` marker(s).
