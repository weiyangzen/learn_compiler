# Research: sources/llvm-project/libcxx/test/std/utilities/const.wrap.class/comma.pass.cpp

## Purpose

This test verifies that the comma operator is deleted for two `std::constant_wrapper` operands, while mixed wrapper/runtime comma expressions still use built-in behavior.

## Important APIs/Data Structures

The tested API is the deleted `operator,(L, R)` for constexpr-parameter operands. Local fixtures include `WithOps`, `NoOps`, and the `HasComma` concept.

## Control Flow

Static assertions confirm comma is unavailable for two wrappers, even when the underlying type has a comma operator. Additional assertions confirm mixed wrapper and `int` operands remain valid. `test()` validates the mixed runtime result type and value.

## Dependencies

It includes `<cassert>`, `<concepts>`, and `<utility>`. C++26 mode is required, and an unused-value warning is disabled.

## Integration Points

The file complements the binary-operator tests by covering the special comma operator rule. It protects against accidental constant-wrapper propagation through comma expressions.

## Risks

If comma were forwarded like other operators, it could silently discard left operands while producing surprising wrapper results. If mixed comma were blocked, ordinary C++ expression behavior around wrappers would regress.

## Test/Build Signals

Static assertions are the primary signal for the deleted overload. Runtime and constexpr execution of `test()` confirm mixed comma semantics.
