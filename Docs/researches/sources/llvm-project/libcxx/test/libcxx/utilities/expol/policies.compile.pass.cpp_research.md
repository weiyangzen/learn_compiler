# Research: sources/llvm-project/libcxx/test/libcxx/utilities/expol/policies.compile.pass.cpp

## Purpose
This compile-only test ensures libc++ execution policy objects cannot be copied, moved, assigned, or default-constructed by users. The intent is to prevent user code from depending on policy object copyability.

## Important APIs/data structures
The file checks `std::execution::sequenced_policy`, `parallel_policy`, `parallel_unsequenced_policy`, and, in C++20 or later, `unsequenced_policy`. It uses standard type traits for constructibility and assignability.

## Control flow
There is no runtime flow. The test is a flat list of negative `static_assert`s for each policy type and operation.

## Dependencies
It includes `<execution>`, `<type_traits>`, and `test_macros.h`. It is unsupported before C++17 and when libc++ lacks the incomplete PSTL configuration needed by the test.

## Integration points
The test targets the parallel algorithms execution-policy surface in libc++. The `TEST_STD_VER` macro gates the C++20-only unsequenced policy checks.

## Risks
If execution policy implementation changes make these types constructible or assignable, user-visible behavior changes. The test also depends on libc++ PSTL availability configuration.

## Test/build signals
Passing signal is successful compilation with every trait evaluating false. A failed static assertion identifies an execution policy operation that became available.
