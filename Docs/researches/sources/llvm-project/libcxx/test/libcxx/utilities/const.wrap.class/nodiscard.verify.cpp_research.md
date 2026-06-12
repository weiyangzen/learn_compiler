# Research: sources/llvm-project/libcxx/test/libcxx/utilities/const.wrap.class/nodiscard.verify.cpp

## Purpose
Verifies C++26 `std::constant_wrapper` operations are marked `[[nodiscard]]`.

## Important APIs/Data Structures
`std::cw`, `std::constant_wrapper`, unary/binary arithmetic and bitwise operators, logical operators, pointer/member operators, increment/decrement, compound assignment, call, and subscript operators.

## Control Flow
The test defines an `Ops` type supporting many operators, then discards results of constant-wrapper operations and expects nodiscard warnings for each expression.

## Dependencies
Includes `<utility>` and requires C++26 or newer.

## Integration Points
Protects annotations on the constant-wrapper API surface introduced for compile-time values.

## Risks
Large operator surface makes the test sensitive to overload additions and warning placement. It is diagnostic-only.

## Test/Build Signals
Passing means ignored constant-wrapper operation results are diagnosed as intended.
