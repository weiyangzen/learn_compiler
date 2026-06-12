# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/priority.queue/priqueue.members/empty.verify.cpp

## Purpose
This negative verify test covers member `empty` for std::priority_queue. The in-file standard synopsis/comment points at: `<queue>`.

## Important APIs/Data Structures
Documented API under test: `<queue>`. Important symbols and fixtures appearing in the file: `std::priority_queue`, `priority_queue`, `f`. The underlying data structure is the priority-queue adaptor over a sequence container, with comparator-controlled heap semantics.

## Control Flow
The file is compiled by lit as a negative test. Its control flow is intentionally minimal; invalid declarations or calls are placed in reachable code or at namespace scope so diagnostics can be matched.

## Dependencies
Standard/library includes: `queue`.

## Integration Points
Integrated into the libc++ `test/std/containers` lit tree; the path mirrors the C++ standard clause being exercised.

## Risks
Priority-queue tests are sensitive to heap ordering and comparator preservation; a container can hold the right elements while violating heap invariants or top ordering. Negative tests must keep diagnostics stable enough for lit while still checking the intended constraint instead of an incidental parse error. Noexcept tests can fail silently in implementation changes if the expression under test stops instantiating the same underlying container operation.

## Test/Build Signals
File suffix marks this as a negative verify test. Lit annotations: UNSUPPORTED: c++03, c++11, c++14, c++17. Diagnostic expectations are embedded as 1 `expected-warning` marker(s).
