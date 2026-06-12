# Research: sources/llvm-project/libcxx/test/std/utilities/function.objects/bind/func.bind/func.bind.bind/invoke_function_object.pass.cpp

## Purpose
Regression test for PR22003: checking whether a bound argument is a nested bind expression must not instantiate an unrelated function object's templated call operator.

## Important APIs and Data Structures
Defines `DummyUnaryFunction` and `BadUnaryFunction`; `BadUnaryFunction::operator()` contains a deliberately failing `static_assert` if instantiated.

## Control Flow
`main` binds `DummyUnaryFunction()` with `BadUnaryFunction()` as a stored argument and invokes the resulting closure, then repeats through `std::bind<long>`. Success means bind's nested-bind detection did not instantiate the bad call operator.

## Dependencies
Depends on `<functional>` and `test_macros.h`; the source relies on type-trait behavior available through the standard library headers pulled in by `<functional>`.

## Integration Points
Covers `std::bind`'s implementation detail that classifies bound subexpressions without eagerly checking invocability of arbitrary function objects.

## Risks
If the implementation probes callability too aggressively, this test becomes a compile-time failure and real generic function objects could be instantiated with invalid placeholder types.

## Test and Build Signals
Unsupported in C++03. Passing is compile-time plus a simple runtime invocation of both inferred and explicit-return bind closures.
