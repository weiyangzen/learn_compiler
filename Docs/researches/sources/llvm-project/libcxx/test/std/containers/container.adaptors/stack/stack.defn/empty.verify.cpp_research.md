# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/stack/stack.defn/empty.verify.cpp

## Purpose
This negative verify test covers member `empty` for std::stack. The in-file standard synopsis/comment points at: `<stack>`.

## Important APIs/Data Structures
Documented API under test: `<stack>`. Important symbols and fixtures appearing in the file: `std::stack`, `stack`, `f`. The underlying data structure is the stack adaptor, exposing LIFO access through `top`, `push`, `pop`, and `emplace`.

## Control Flow
The file is compiled by lit as a negative test. Its control flow is intentionally minimal; invalid declarations or calls are placed in reachable code or at namespace scope so diagnostics can be matched.

## Dependencies
Standard/library includes: `stack`.

## Integration Points
Integrated into the libc++ `test/std/containers` lit tree; the path mirrors the C++ standard clause being exercised.

## Risks
Stack adaptor tests depend on correct forwarding to the underlying container back operations and on preserving LIFO order across copies, moves, and swaps. Negative tests must keep diagnostics stable enough for lit while still checking the intended constraint instead of an incidental parse error. Noexcept tests can fail silently in implementation changes if the expression under test stops instantiating the same underlying container operation.

## Test/Build Signals
File suffix marks this as a negative verify test. Lit annotations: UNSUPPORTED: c++03, c++11, c++14, c++17. Diagnostic expectations are embedded as 1 `expected-warning` marker(s).
